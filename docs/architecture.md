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

![Reference architecture of a Kubernetes container platform](images/architecture.svg)

Alt text (English): Reference architecture of a Kubernetes container platform. Developers push code to a repository. A CI/CD pipeline builds, scans and signs images, pushes them to a registry, and deploys to the cluster. Traffic enters through an ingress that terminates TLS. The control plane manages worker nodes, which run one namespace per team with a default-deny network policy and a resource quota. Secrets come from a secret manager, cloud access uses federated identity, and audit and runtime logs are stored outside the cluster. Six trust boundaries are marked B1 to B6.

Texto alternativo (español): Arquitectura de referencia de una plataforma de contenedores en Kubernetes. Los desarrolladores envían código a un repositorio. Un pipeline de CI/CD construye, escanea y firma las imágenes, las envía a un registro y despliega en el clúster. El tráfico entra por un ingress que termina TLS. El plano de control administra los nodos de trabajo, que ejecutan un namespace por equipo con una política de red default-deny y una cuota de recursos. Los secretos vienen de un gestor de secretos, el acceso a la nube usa identidad federada, y los logs de auditoría y de runtime se guardan fuera del clúster. Los seis límites de confianza están marcados de B1 a B6.
