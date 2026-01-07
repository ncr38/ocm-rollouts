# Architecture

Here is an overview of all the components that take part in a deployment managed by Multi Cluster Rollouts.

[![Multi Cluster Rollouts Architecture](architecture-assets/ocm-rollout-hld.png)](architecture-assets/ocm-rollout-hld.png)

## ManifestWorkRollout controller

This is the main controller that monitors the cluster for events and reacts whenever a resource of type `ManifestWorkRollout` is changed. The controller
will read all the details of the rollout and bring the cluster to the same state as described in the rollout definition.

More Implementation details can be found in the [rollout-controller](rollout-controller.md) page.

## ManifestWorkRollout resource

The ManifestWorkRollout resource is a custom Kubernetes resource introduced for Change Management across clusters. It stores a common base helm value for all the clusters and also cluster specific overrides. To allow helm values to be generated for each cluster, the controller also stores chart configs required for template generation.


## ManifestWorkRevisionSet controller

The ManifestWorkRevisionSet controller is a custom Kubernetes controller introduced for generating manifestWorks for each cluster as requested by Rollout Controller. It is created with a copy of rollout spec at every revision to the ManifestWorkRollout resource. 

More Implementation details can be found in the [revisionset-controller](revisionset-controller.md) page.


## ManifestWorkRevisionSet resources
These are instances of the `ManifestWorkRevisionSet` resource. The controller will create a revision set for each version of the rollout and manage the lifecycle of the revision set i.e. adding clusters to it and removing clusters from it as well as delete them as per the configured history limit.

Note also that the revision sets that take part in a Rollout are fully managed by the controller in an automatic way. You should not tamper with them with external tools or even direct Spec/Status updates.
