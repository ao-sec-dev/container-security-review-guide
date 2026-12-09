# Reference architecture reviewed by this guide

This guide reviews a generic Kubernetes container platform. The components and trust boundaries match `threat-model/stride.md`.

## Layers

1. **Source and build.** Developers push code. CI builds images, scans them, and runs policy checks.
2. **Registry.** Stores images. Only approved registries are allowed in the cluster.
3. **Control plane.** The managed Kubernetes API server and etcd. Access is limited to single sign-on identities and the deployment pipeline.
4. **Worker nodes.** Run containers. Patched on a fixed window.
5. **Workloads.** One namespace per team, with resource quotas and a default-deny network policy.
6. **Edge.** An ingress receives traffic from outside the cluster and terminates TLS.
7. **Secrets and identity.** Secrets come from an external secret manager. Workloads use federated identity to reach cloud APIs.
8. **Observability.** Audit logs and runtime alerts are stored outside the cluster and routed to an on-call owner.

## Trust boundaries

The six boundaries are listed in `threat-model/stride.md`: workstation to repository, pipeline to registry and cluster, internet to ingress, control plane to nodes, namespace to namespace, and cluster to secret manager and cloud APIs.

## Diagram

Pending. The diagram goes in `docs/images/` as SVG or PNG, under 300 KB, with alt text in English and Spanish.
