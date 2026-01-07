# Rollout Controller Architecture

## 🎯 Overview

The `ManifestWorkRollout` controller is the main orchestrator responsible for:
1. **Managing RevisionSet lifecycle** - Creating, scaling, and cleaning up RevisionSets
2. **Progressive rollout execution** - Advancing through canary steps
3. **Revision history management** - Maintaining configurable history limits
4. **Status synchronization** - Tracking rollout progress and health

## 📋 Core Responsibilities

### 1. RevisionSet Scaling

The controller manages RevisionSets based on the rollout strategy:

```text
Rollout Spec Change
    ↓
Compute Helm Config Hash
    ↓
Find or Create RevisionSet
    ↓
Scale RevisionSet (add/remove clusters)
    ↓
Update Rollout Status
```

**Key Concepts:**
- **New RevisionSet**: Current version being rolled out (identified by helm config hash)
- **Stable RevisionSet**: Previously successful version (marked with `rollout.growwinfra.in/stable: "true"`)
- **Other RevisionSets**: Historical versions (candidates for cleanup)

### 2. Revision History Limit

The controller maintains separate history limits for Beta and Prod RevisionSets using a single configuration field:

**Configuration:**
```yaml
spec:
  revisionHistoryLimit: 10  # Applies to Prod RevisionSets (default: 5)
                            # Beta RevisionSets always use default: 1
```

**How it works:**
- **Prod RevisionSets**: Uses `spec.revisionHistoryLimit` (default: 5 if not specified)
- **Beta RevisionSets**: Always uses hardcoded limit of 1 (short-lived, cleaned up aggressively)

**Cleanup Process:**
```text
Reconcile Triggered
    ↓
Identify Old RevisionSets (not stable, not current)
    ↓
Separate by State (Beta vs Prod)
    ↓
Sort by Creation Timestamp (oldest first)
    ↓
Delete Excess RevisionSets beyond limit
```

**Example:**
- If `revisionHistoryLimit: 10` and you have 15 Prod RevisionSets
- Controller deletes the 5 oldest Prod RevisionSets
- Stable and current RevisionSets are never deleted
- Beta RevisionSets are kept to a maximum of 1 old revision

### 3. Rollout Progression

The controller advances through canary steps based on the strategy:

**Step Types:**
- **Pause**: Halt progression (manual or duration-based)
- **SetWeight**: Define cluster distribution
- **Analysis**: Trigger analysis runs (future)

**Progression Flow:**
```text
Step 1: Deploy to Beta clusters
    ↓ (pause/wait)
Step 2: Deploy to 25% Prod clusters
    ↓ (pause/wait)
Step 3: Deploy to 50% Prod clusters
    ↓ (pause/wait)
Step 4: Deploy to 100% Prod clusters
    ↓
Mark as Stable
```

### 4. Rollback Detection

The controller automatically detects rollbacks within a configured window:

**Rollback Window:**
```yaml
spec:
  rollbackWindow:
    revisions: 5  # Fast-track rollbacks within last 5 revisions
```

**Behavior:**
- If rolling back to a version within the window → Skip all steps, promote immediately
- If rolling back to an older version → Follow normal canary steps

## 🔄 Reconciliation Loop

### High-Level Flow

```text
1. Fetch Rollout
    ↓
2. Get All RevisionSets (owned by rollout)
    ↓
3. Identify New/Stable/Other RevisionSets
    ↓
4. Reconcile RevisionSet (create/update)
    ↓
5. Scale Clusters (add/remove from RevisionSets)
    ↓
6. Advance Canary Steps (if applicable)
    ↓
7. Cleanup Old RevisionSets (history limit)
    ↓
8. Update Rollout Status
```

### Key Operations

| Operation | Description |
|-----------|-------------|
| **Hash Computation** | Calculate hash from `chartConfigs` + `helmValues` to identify unique versions |
| **RevisionSet Lookup** | Find existing RevisionSet by hash or create new one |
| **Cluster Assignment** | Determine which clusters belong to which RevisionSet based on strategy |
| **Step Advancement** | Move to next step when current step completes |
| **Pause Handling** | Respect manual pauses and duration-based pauses |
| **Promotion** | Mark new RevisionSet as stable when rollout completes |

## 📊 Status Management

The controller maintains comprehensive status information:

```yaml
status:
  phase: Progressing                    # Healthy, Progressing, Paused, Completed
  currentHelmValuesHash: "abc123"       # Hash of current version
  stableRevisionSet: "xyz789"           # Hash of stable version
  currentStepIndex: 2                   # Current canary step (0-indexed)
  promoteFull: false                    # Fast-track to completion
  observedGeneration: 5                 # Last processed spec generation
  
  conditions:
    - type: Progressing
      status: "True"
      reason: "RolloutProgressing"
      message: "Rollout is progressing through canary steps"
  
  pauseConditions:
    - reason: PauseStep
      startTime: "2025-12-10T10:00:00Z"
```

## 🧹 Cleanup Strategy

### Revision History Limits

**Beta RevisionSets:**
- Hardcoded limit: 1
- Cleaned up very aggressively (short-lived)
- Only the most recent beta version retained

**Prod RevisionSets:**
- Configurable via `spec.revisionHistoryLimit` (default: 5)
- Retained longer for rollback capability
- Historical audit trail

**Protected RevisionSets:**
- ✅ Current RevisionSet (being rolled out)
- ✅ Stable RevisionSet (marked with label)
- ❌ Old RevisionSets (beyond history limit)

### Cleanup Timing

Cleanup occurs during every reconciliation:
1. After successful RevisionSet reconciliation
2. Before updating rollout status
3. Only when history limit is exceeded

## 🎯 Key Features

| Feature | Implementation |
|---------|---------------|
| **Hash-based versioning** | ✅ Unique RevisionSet per helm config |
| **Canary progression** | ✅ Step-by-step cluster rollout |
| **Pause support** | ✅ Manual and duration-based pauses |
| **Rollback detection** | ✅ Fast-track within rollback window |
| **History management** | ✅ Limits for number of revision sets |
| **Status tracking** | ✅ Phase, conditions, step index |
| **Collision handling** | ✅ Collision counter for hash conflicts |

## 🔍 Related Components

- **RevisionSet Controller**: Generates ManifestWorks for each cluster → [revisionset-controller.md](revisionset-controller.md)
- **Pause Controller**: Manages pause conditions and duration-based pauses
- **Hash Utilities**: Computes consistent hashes for helm configs

---

**Summary**: The Rollout controller orchestrates progressive delivery by managing RevisionSet lifecycle, advancing through canary steps, and maintaining revision history limits for both Beta and Prod environments. 🚀
