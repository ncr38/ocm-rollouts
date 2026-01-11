# OCM Rollouts

Multi-cluster progressive delivery operator built on Open Cluster Management (OCM).

## 📚 Documentation

### Getting Started
- **[Architecture Overview](docs/architecture.md)** - High-level system architecture and component interactions
- **[Core Concepts](docs/concepts.md)** - Key resources and their relationships (ManifestWorkRollout, ManifestWorkRevisionSet, ManifestWork)

### Controller Implementation
- **[Rollout Controller](docs/rollout-controller.md)** - Main orchestrator managing RevisionSet lifecycle and progressive rollout execution
- **[RevisionSet Controller](docs/revisionset-controller.md)** - Generates Helm manifests and creates/updates ManifestWorks for target clusters

## 🚀 Quick Overview

This operator enables progressive delivery of applications across multiple Kubernetes clusters using:
- **Canary deployments** with configurable steps
- **Helm-based manifest generation** with cluster-specific overrides
- **OCM ManifestWork** for multi-cluster deployment
- **Revision history management** for rollback capability

## 🏗️ Architecture

```text
ManifestWorkRollout (defines rollout strategy)
    ↓ creates
ManifestWorkRevisionSet (version snapshot)
    ↓ generates
ManifestWork (OCM resource)
    ↓ deploys to
Managed Clusters
```

For detailed architecture diagrams and component interactions, see [Architecture](docs/architecture.md).
