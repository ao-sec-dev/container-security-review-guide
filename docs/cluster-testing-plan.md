# Cluster testing plan

This document outlines how to test the criteria and worked example in `container-security-review-guide` against a real Kubernetes cluster, which Kubernetes distributions fit each set of criteria, and the phased execution order.

## Cluster options by criterion coverage

Manifest-only scans (`kube-linter` and `kubescape`) cover workload definitions and basic manifest checks, leaving cluster-level, admission, and runtime controls as `not assessed`. Choosing the right Kubernetes cluster depends on which criteria are being tested:

| Criterion group | `kind` + Calico | `k3s` / `k3d` | `kubeadm` in VMs | Managed Kubernetes (EKS) |
|---|---|---|---|---|
| `WL-01` to `WL-06`, `IMG-04` (Pod Security Admission `restricted`) | Full (built-in PSA) | Full | Full | Full |
| `NET-01` (`default-deny` NetworkPolicy) | Full only with `disableDefaultCNI: true` and Calico/Cilium | Full (`kube-router`) | Full (Calico/Cilium) | Full (VPC CNI policy or Calico) |
| `IAM-01`, `IAM-02`, `GOV-01` (RBAC, SA tokens, `ResourceQuota`) | Full | Full | Full | Full |
| `CL-01` (API server network restriction) | Partial (loopback/container network) | Partial | Full (host firewall and bind address) | Full (private endpoint and CIDR allowlist) |
| `CL-02` (Audit logs stored outside cluster) | Partial (`kubeadmConfigPatches`) | Partial | Full (`kube-apiserver` audit policy shipped off-node) | Full (control plane logging) |
| `CL-03` (Kubernetes version in support window) | Full (pinned node image) | Full | Full | Full |
| `CL-04` (Secrets encrypted at rest in `etcd`) | Partial (`kubeadmConfigPatches`) | Poor (SQLite/kine by default; non-standard `etcd` layout) | Full (`EncryptionConfiguration` verified with `etcdctl`) | Full (KMS envelope encryption) |
| `CL-05` (Node OS patched within window) | Not realistic (ephemeral container node) | Not realistic | Full (real Linux VM OS and kernel) | Full (managed node images) |
| CIS `kube-bench` | Partial (containerized node paths cause noise) | Poor (single binary breaks default CIS paths) | Full (standard `/etc/kubernetes/manifests/*.yaml`) | Partial (worker checks only) |
| `IMG-01`, `IMG-06` (Kyverno admission policies) | Full | Full | Full | Full |
| `RT-01` (Falco runtime detection) | Environment-dependent (host container VM kernel) | Environment-dependent | Full (dedicated Linux VM kernel for eBPF) | Full |
| `IAM-03`, `IAM-04`, `IMG-02`, `IMG-05`, `SEC-02`, `SEC-03`, `CI-01`, `CI-02` | Out of cluster scope | Out of cluster scope | Out of cluster scope | Partial (cloud IAM/KMS only) |

## Phased strategy

### Phase 1 (Option A): Local `kind` cluster with Calico

Best for validating the `examples/demo-platform/` workloads, Pod Security Admission (`restricted`), real `NetworkPolicy` enforcement (`NET-01`), `ResourceQuota` (`GOV-01`), and an initial `kubescape` cluster baseline scan without VM overhead.

Key requirements:
- Disable `kind`'s default CNI (`kindnet`), because `kindnet` does not enforce `NetworkPolicy`.
- Install Calico as the CNI so `default-deny` policies actually drop traffic.
- Store all ephemeral cluster configs and scan outputs in a gitignored local directory (`.local-lab/`).

### Phase 2 (Option B): `kubeadm` cluster on Linux VMs

Planned next step to validate control-plane and host criteria (`CL-01` through `CL-05`) that cannot be realistically tested inside container-based clusters:
- Two Linux VMs (`control-plane` + `worker`) provisioned with `containerd`, `kubelet`, `kubeadm`, and Calico.
- Run `kube-bench` against standard `/etc/kubernetes/manifests/` files for CIS Kubernetes Benchmark verification.
- Enable `kube-apiserver` audit logging (`CL-02`) and `EncryptionConfiguration` for `etcd` (`CL-04`), verifying ciphertext directly with `etcdctl`.
- Use a dedicated Linux kernel for `RT-01` runtime detection tests (Falco).

### Phase 3 (Option C): Managed cloud cluster (EKS)

Covered in `terraform-secure-eks` for cloud-specific controls: private API endpoint (`CL-01`), CloudWatch audit logs (`CL-02`), KMS secrets encryption (`CL-04`), and IRSA/OIDC federated workload identity (`IAM-03`).

## Phase 1 test suite

All Phase 1 outputs remain local in `.local-lab/results/` (gitignored) and do not modify the repository's review records:

1. **Cluster baseline:** `kubescape scan framework nsa` on the clean cluster before deploying workloads.
2. **Insecure baseline (`examples/demo-platform/insecure/app.yaml`):** deploy into an unrestricted namespace (`team-a`) to confirm the default cluster admits privileged/root/`hostNetwork` pods.
3. **Pod Security Admission (`WL-01`, `WL-02`, `WL-04`, `WL-05`, `IMG-04`):** apply `pod-security.kubernetes.io/enforce=restricted` to `team-a`, trigger a rollout restart, and confirm ReplicaSet events reject the insecure pod spec.
4. **Hardened workload (`examples/demo-platform/hardened/app.yaml`):** deploy into `team-a-hardened` with `enforce=restricted` and a test-only `demo-app-db` secret; verify admission passes and inspect container runtime behavior (`readOnlyRootFilesystem: true` + `runAsUser: 10001`).
5. **`NetworkPolicy` enforcement (`NET-01`):** probe traffic to/from `demo-app` with a temporary client pod to verify Calico blocks connections under `default-deny`.
6. **Quota check (`GOV-01`):** test a namespace `ResourceQuota` object and verify admission enforcement.
7. **Post-hardening scan:** re-run `kubescape scan` on `team-a-hardened` and compare with the baseline.
