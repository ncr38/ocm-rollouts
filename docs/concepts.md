# Core Concepts

This document defines the key concepts and resources used in the OCM Rollout Operator.

## ManifestWorkRollout

**ManifestWorkRollout** is the primary custom resource that orchestrates progressive delivery across multiple clusters.

### Purpose
- Defines the desired state for a multi-cluster deployment
- Specifies which clusters participate in the rollout
- Controls the rollout strategy (canary steps, pauses, cluster distribution)
- Allows using Helm chart and values configurations to generate manifests for each cluster

### Key Characteristics
- **Cluster-scoped resource** (no namespace)
- **Owns RevisionSets** - Creates and manages RevisionSet resources for each version of rollout spec
- **Hash-based revisions** - Uses hash of `chartConfigs` + `helmValues` to identify unique revisions
- **Progressive rollout** - Advances through defined steps
- **Pause support** - Can be paused manually or automatically at specific steps (Similar to argo-rollouts)

### Lifecycle
```text
1. User creates/updates Rollout
2. Controller computes helm config hash
3. Controller creates/finds RevisionSet for this version
4. Controller assigns clusters to RevisionSet based on strategy
5. Controller advances through canary steps
6. Controller marks RevisionSet as stable when complete
7. Controller cleans up old RevisionSets based on history limit
```

### Deployment Strategy

The Rollout controller follows a specific order when deploying changes:

1. **Beta clusters first**: Always deploys to Beta clusters before Prod clusters
2. **Latest RevisionSet priority**: When selecting clusters, picks from the latest RevisionSets first
3. **Older RevisionSets next**: If more clusters needed, picks from older RevisionSets
4. **setClusterCount**: Defines total number of clusters to forward changes to at each step

**Example**: If you have 1 Beta cluster and 5 Prod clusters:
- `setClusterCount: 1` → Deploys to Beta cluster
- `setClusterCount: 3` → Deploys to Beta + 2 Prod clusters (from latest RevisionSet)
- `setClusterCount: 6` → Deploys to all clusters

### Example
```yaml
apiVersion: rollout.growwinfra.in/v1beta1
kind: ManifestWorkRollout
metadata:
  name: user-service
spec:
  clusters:
    - name: prod-us-east-1
      type: Beta
    - name: prod-us-west-1
      type: Prod
    - name: prod-us-west-2
      type: Prod
  
  revisionHistoryLimit: 5
  
  strategy:
    maxSurge: 1
    steps:
      - setClusterCount: 1  # Forward changes to 1 cluster (Beta first)
      - pause: {}           # Manual pause
      - setClusterCount: 2  # Forward changes to 2 clusters total
      - pause:
          duration: "30m"   # Auto-resume after 30 minutes
      - setClusterCount: 3  # Forward changes to all 3 clusters
  
  chartConfigs:
    - url: "http://nexus-artifactory.groww.tech/repository/helm-templates"
      name: "application-helm-charts"
      version: "4.5.3"
      releaseName: "user-service"
      releaseNamespace: "default"
  
  helmValues:
    commonValues:
      application-helm-charts: |
        replicas: 4
        image:
          tag: "v1.2.3"
    clusterOverrides:
      prod-us-east-1:
        application-helm-charts: |
          replicas: 2
```

---

## ManifestWorkRevisionSet

**ManifestWorkRevisionSet** represents a specific version of a Rollout and is responsible for generating ManifestWorks for assigned clusters.

### Purpose
- Represents a snapshot of Rollout configuration at a specific version
- Generates Helm manifests using commonValues and clusterOverrides for each target cluster
- Creates ManifestWork resources to deploy manifests to clusters
- Tracks which clusters have been applied

### Key Characteristics
- **Cluster-scoped resource** (no namespace)
- **Owned by Rollout** - Automatically created and deleted by Rollout controller
- **Immutable spec** - Once created, spec should not be modified (create new RevisionSet instead)
- **State-aware** - Can be Beta or Prod state
- **Revision tracking** - Annotated with monotonically increasing revision numbers

### Lifecycle
```text
1. Rollout controller creates RevisionSet with copy of Rollout spec
2. RevisionSet controller generates Helm manifests for each cluster
3. RevisionSet controller creates ManifestWork in each cluster namespace
4. RevisionSet controller updates status with applied clusters
5. When Rollout is updated, new RevisionSet is created
6. Old RevisionSets are cleaned up based on history limit
```

### Annotations
- `rollout.growwinfra.in/revision`: Monotonically increasing revision number
- `rollout.growwinfra.in/prod-revision`: Production revision number (only when promoted to Prod)

### Labels
- `rollout.growwinfra.in/stable`: Set to `"true"` on the current stable RevisionSet
- `rollout.growwinfra.in/rollout-hash`: Hash of the Rollout's helm configs (for lookup)

### Example
```yaml
apiVersion: rollout.growwinfra.in/v1beta1
kind: ManifestWorkRevisionSet
metadata:
  name: test-service-rev-5
  labels:
    rollout.growwinfra.in/stable: "true"
    rollout.growwinfra.in/rollout-hash: "abc123def456"
  annotations:
    rollout.growwinfra.in/revision: "5"
    rollout.growwinfra.in/prod-revision: "3"
  ownerReferences:
    - apiVersion: rollout.growwinfra.in/v1beta1
      kind: ManifestWorkRollout
      name: test-service
      controller: true
spec:
  state: Prod
  
  targetClusters:
    - name: prod-us-west-1
      type: Prod
    - name: prod-us-west-2
      type: Prod
  
  chartConfigs:
    - url: "http://nexus-artifactory.groww.tech/repository/helm-templates"
      name: "application-helm-charts"
      version: "4.5.3"
      releaseName: "test-service"
      releaseNamespace: "default"
  
  helmValues:
    commonValues:
      application-helm-charts: |
        replicas: 4
    clusterOverrides:
      prod-us-west-1:
        application-helm-charts: |
          replicas: 6

status:
  appliedClusters:
    - prod-us-west-1
    - prod-us-west-2
  observedGeneration: 1
```

---

## OCM ManifestWork

**ManifestWork** is an Open Cluster Management (OCM) resource that represents a set of Kubernetes manifests to be deployed on a managed cluster.

### Purpose
- Delivers Kubernetes manifests from hub cluster to managed (spoke) clusters
- Provides feedback on deployment status
- Supports different update strategies (Update, ServerSideApply, CreateOnly)
- Enables centralized management of multi-cluster deployments

### Key Characteristics
- **Namespaced resource** - Created in the managed cluster's namespace on hub
- **Owned by RevisionSet** - Automatically created and deleted by RevisionSet controller
- **ServerSideApply strategy** - Uses Kubernetes Server-Side Apply for conflict-free updates
- **Status feedback** - Reports applied/available/degraded conditions back to hub
- **Orphan delete policy** - Resources on managed cluster are orphaned (not deleted) when ManifestWork is deleted

### How It Works
```text
Hub Cluster:
  1. RevisionSet controller creates ManifestWork in cluster namespace
  2. ManifestWork contains all Kubernetes manifests to deploy
  3. ManifestWork specifies ServerSideApply update strategy

Managed Cluster:
  1. OCM work-agent watches for ManifestWorks
  2. Agent applies manifests to the managed cluster
  3. Agent reports status back to hub cluster
```

### Update Strategies

**ServerSideApply** (Used by this operator):
- Field-level ownership tracking
- Multiple controllers can manage same resource
- Conflicts resolved automatically
- Force flag overrides other field managers

**Update**:
- Traditional update approach
- Replaces entire resource
- Can cause conflicts with other controllers

**CreateOnly**:
- Creates resource only if it doesn't exist
- Never updates existing resources

### Example
```yaml
apiVersion: work.open-cluster-management.io/v1
kind: ManifestWork
metadata:
  name: test-service
  namespace: prod-us-west-1  # Managed cluster namespace
  labels:
    rollout.growwinfra.in/revisionset: test-service-rev-5
    rollout.growwinfra.in/cluster: prod-us-west-1
  ownerReferences:
    - apiVersion: rollout.growwinfra.in/v1beta1
      kind: ManifestWorkRevisionSet
      name: test-service-rev-5
      controller: true
spec:
  workload:
    manifests:
      - apiVersion: apps/v1
        kind: Deployment
        metadata:
          name: test-service
          namespace: default
        spec:
          replicas: 6
          # ... deployment spec
  
  manifestConfigs:
    - resourceIdentifier:
        group: apps
        resource: deployments
        namespace: default
        name: test-service
      updateStrategy:
        type: ServerSideApply
        serverSideApply:
          force: true
          fieldManager: ocm-rollout-operator
  
  # DeleteOption set to Orphan - resources remain on cluster when ManifestWork is deleted
  deleteOption:
    propagationPolicy: Orphan

status:
  conditions:
    - type: Applied
      status: "True"
      reason: AppliedManifestWorkComplete
    - type: Available
      status: "True"
      reason: ResourcesAvailable
```

---

## Resource Relationships

```text
ManifestWorkRollout (1)
    ↓ owns
ManifestWorkRevisionSet (many)
    ↓ owns
ManifestWork (many - one per cluster)
    ↓ deploys to
Managed Cluster Resources (Deployments, Services, etc.)
```

### Ownership Chain
- **Rollout owns RevisionSets**: When Rollout is deleted, all RevisionSets are deleted
- **RevisionSet owns ManifestWorks**: When RevisionSet is deleted, all ManifestWorks are deleted
- **ManifestWork manages resources**: When ManifestWork is deleted, resources on managed cluster are **orphaned** (not deleted) due to `deleteOption: Orphan` policy

### Garbage Collection
Kubernetes garbage collection automatically handles cleanup:
1. Delete Rollout → All RevisionSets deleted → All ManifestWorks deleted
2. Delete RevisionSet → All its ManifestWorks deleted
3. Rollout controller deletes old RevisionSets based on `revisionHistoryLimit`

---

## Key Concepts Summary

| Concept | Scope | Purpose | Managed By |
|---------|-------|---------|------------|
| **ManifestWorkRollout** | Cluster | Orchestrates multi-cluster progressive delivery | User |
| **ManifestWorkRevisionSet** | Cluster | Represents a version, generates ManifestWorks | Rollout Controller |
| **ManifestWork** | Namespace | Delivers manifests to managed cluster | RevisionSet Controller |
| **Managed Resources** | Cluster | Actual workloads (Deployments, Services, etc.) | OCM Work Agent |

---

## Additional Concepts

### Revision Numbers
- **Revision**: Monotonically increasing number for all RevisionSets (Beta and Prod)
- **Prod Revision**: Separate counter for RevisionSets promoted to Prod state
- Used for tracking and rollback detection

### Rollout States
- **Beta**: Initial deployment to beta/staging clusters
- **Prod**: Deployment to production clusters

### Rollout Phases
- **Healthy**: Rollout is stable and healthy
- **Progressing**: Rollout is actively deploying
- **Paused**: Rollout is paused (manual or automatic)
- **Completed**: Rollout finished successfully
- **Failed**: Rollout encountered an error

### Pause Reasons
- **PauseStep**: Paused at a defined pause step
- **Manual**: User manually paused via `spec.paused: true`

### Rollback Window
- Defines number of recent revisions that can be fast-tracked on rollback
- If rolling back to a version within the window, skip all canary steps
- If rolling back to older version, follow normal canary progression

---

## Related Documentation

- [Architecture Overview](architecture.md)
- [Rollout Controller Details](rollout-controller.md)
- [RevisionSet Controller Details](revisionset-controller.md)
- [OCM Documentation](https://open-cluster-management.io/concepts/manifestwork/)
