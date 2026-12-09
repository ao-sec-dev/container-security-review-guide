# Threat model: Kubernetes container platform (STRIDE and ATT&CK)

This model describes a generic Kubernetes platform. It is a reference for reviews, not a description of any real environment.

Each threat is mapped to a technique in the MITRE ATT&CK Matrix for Containers, version 18 (October 2025 release). Techniques marked † are Enterprise techniques that are also used against containers. They have not been checked against the Containers matrix in this revision, and must be confirmed before publishing.

## Scope and assumptions

- A managed Kubernetes control plane, with worker nodes in a private network.
- Workloads run in namespaces, one per team.
- Images are built in CI and stored in a private registry.
- Secrets are stored in an external secret manager and synced into the cluster.
- Developers use single sign-on to reach the cluster, and CI uses federated identity.

## Components

| Component | Role |
|---|---|
| Developer workstation | Writes code and manifests |
| CI/CD pipeline | Builds images, runs scans and policy checks, deploys |
| Container registry | Stores images |
| Kubernetes API server | Entry point for all cluster operations |
| etcd | Stores cluster state, including Kubernetes Secrets |
| Worker node and kubelet | Runs containers |
| Workload pods | Run the application |
| Ingress | Receives traffic from outside the cluster |
| Secret manager | Holds secret values outside the cluster |
| Audit and runtime logs | Record actions and alerts |

## Trust boundaries

1. Developer workstation to the source repository.
2. CI/CD pipeline to the registry and to the cluster.
3. Internet to the ingress.
4. Control plane to worker nodes.
5. Namespace to namespace inside the cluster.
6. Cluster to the secret manager and cloud APIs.

## STRIDE and ATT&CK analysis

| Element | Threat | Example | ATT&CK for Containers | Mitigation | Criteria |
|---|---|---|---|---|---|
| Developer workstation | Spoofing | Stolen credentials push a malicious image | T1078 Valid Accounts †; T1525 Implant Internal Image | Single sign-on with MFA, signed commits | IAM-04, SEC-01 |
| CI/CD pipeline | Tampering | A build step is modified to ship a backdoored image | T1525 Implant Internal Image; T1195 Supply Chain Compromise † | Pinned pipeline actions, branch protection, image signing | CI-01, CI-02, IMG-05, IMG-06 |
| Container registry | Tampering | An image tag is re-pointed to a malicious digest, or an unsigned image is pushed | T1525 Implant Internal Image | Pin images by digest, restrict push rights, sign and verify images | IMG-01, IMG-03, IMG-06 |
| API server | Elevation of privilege | A workload token is used to create a privileged pod | T1610 Deploy Container; T1552.007 Unsecured Credentials: Container API | RBAC least privilege, no default token use | IAM-01, IAM-02, WL-01 |
| API server | Information disclosure | Anonymous access reveals cluster state | T1613 Container and Resource Discovery | Restrict API access, audit logs | CL-01, CL-02 |
| etcd | Information disclosure | Secrets are read from a backup | T1552 Unsecured Credentials | Encryption at rest, restricted backups | CL-04 |
| Worker node | Elevation of privilege | A container escapes through a host mount | T1611 Escape to Host | No host mounts, dropped capabilities, read-only root filesystem | WL-03, WL-04, WL-05 |
| Workload pod | Tampering | An attacker runs commands inside a running container | T1609 Container Administration Command | Read-only root filesystem, no exec rights for most users, runtime detection | WL-03, IAM-01, RT-01 |
| Workload pod | Denial of service | One pod consumes all node resources | T1496 Resource Hijacking; T1499 Endpoint Denial of Service | Resource limits and quotas | WL-06, GOV-01 |
| Namespace to namespace | Information disclosure | A pod reaches another team's database | T1613 Container and Resource Discovery | Default-deny network policy | NET-01 |
| Ingress | Spoofing | Traffic is intercepted without encryption | T1557 Adversary-in-the-Middle † | TLS at the ingress, mTLS for sensitive paths | NET-02 |
| Secret manager | Information disclosure | Long-lived static keys are copied into manifests | T1552.007 Unsecured Credentials: Container API | External secrets, rotation, federated identity | SEC-02, SEC-03, IAM-03 |
| Audit and runtime logs | Repudiation | Actions cannot be traced to a person | T1070 Indicator Removal † | Audit logs stored outside the cluster, single sign-on | CL-02, IAM-04 |
| Audit and runtime logs | Tampering | A workload deletes the logs it produced | T1070 Indicator Removal † | Ship logs outside the cluster with restricted write access | CL-02, RT-01 |
| Node operating system | Elevation of privilege | A kernel flaw is used to escape a container | T1611 Escape to Host; T1068 Exploitation for Privilege Escalation † | Patch window, supported versions | CL-03, CL-05 |

## Reviewer notes

- Each row points to criteria IDs in `docs/criteria.md`. A failing criterion shows which threats are open.
- The ATT&CK column shows what an attacker would try. It is the link to detections in `runtime-detection-lab`, where Falco rules cover the Execution and Escape to Host techniques.
- Add a row when the platform adds a component or a trust boundary, and record the change in an ADR.
- Before publishing, check every † entry against the matrix, and update the version if the ATT&CK release changes.
