# Review record: demo platform, hardened version

| Field | Value |
|---|---|
| Platform name | Demo platform (generic example) |
| Review ID | REV-2026-001-hardened |
| Date | 2026-12-08 |
| Reviewer | Demo reviewer (example) |
| Platform owner | Demo application team (example) |
| Kubernetes version | Not applicable (manifest-only review) |
| Benchmark version used (CIS) | Not run. Kubescape NSA framework used instead |
| Scope | `examples/demo-platform/hardened/app.yaml` |
| Out of scope | Running cluster, CI pipeline, identity provider, runtime detection |

Tools and versions: kube-linter 0.8.3, Kubescape 4.0.21 (NSA framework, compliance score 100). Outputs in `results/`.

## Results by criterion

Result values: `pass`, `fail`, `exception`, `not applicable`, `not assessed`.

| ID | Result | Evidence or reason | Exception ID |
|---|---|---|---|
| IMG-01 | not assessed | No registry allowlist in the demo scope. |  |
| IMG-02 | not assessed | No CI pipeline in the demo scope. |  |
| IMG-03 | exception | Pinned to nginxinc/nginx-unprivileged:1.27.5-alpine, not by digest. Accepted until the pipeline records digests. | EXC-2026-001 |
| IMG-04 | pass | runAsNonRoot, runAsUser and runAsGroup set. kube-linter run-as-non-root passed; Kubescape C-0013 passed. Admitted and running under Pod Security Admission `restricted` in Phase 1 `kind` cluster (`docs/cluster-testing-plan.md`). |  |
| IMG-05 | not assessed | No SBOM in the demo scope. |  |
| IMG-06 | not assessed | No image signing in the demo scope. |  |
| WL-01 | pass | privileged: false. kube-linter privileged-container passed; Kubescape C-0057 passed. Admitted under PSA `restricted` in Phase 1 `kind` cluster. |  |
| WL-02 | pass | allowPrivilegeEscalation: false. Kubescape C-0016 passed. Admitted under PSA `restricted` in Phase 1 `kind` cluster. |  |
| WL-03 | pass | readOnlyRootFilesystem: true. Kubescape C-0017 passed. Verified running in Phase 1 `kind` cluster with `nginxinc/nginx-unprivileged:1.27.5-alpine`. |  |
| WL-04 | pass | capabilities drop ALL, checked by manifest inspection. Kubescape C-0046 passed. Admitted under PSA `restricted` in Phase 1 `kind` cluster. |  |
| WL-05 | pass | hostNetwork removed. Kubescape C-0041 and C-0038 passed. Admitted under PSA `restricted` in Phase 1 `kind` cluster. |  |
| WL-06 | pass | CPU and memory requests and limits set. Kubescape C-0270 and C-0271 passed. |  |
| CL-01 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. |  |
| CL-02 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. |  |
| CL-03 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. |  |
| CL-04 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. |  |
| CL-05 | not assessed | Node patching is outside the demo scope. |  |
| IAM-01 | pass | No RBAC bindings in the manifests. Kubescape C-0035 passed. |  |
| IAM-02 | pass | Dedicated ServiceAccount, automountServiceAccountToken: false. Kubescape C-0034 passed. |  |
| IAM-03 | not assessed | No cloud identity configuration in the demo scope. |  |
| IAM-04 | not assessed | Identity provider is outside the demo scope. |  |
| NET-01 | pass | Default-deny NetworkPolicy present. Kubescape C-0030 passed. Enforcement verified in Phase 1 `kind` + Calico cluster (`docs/cluster-testing-plan.md`): traffic to the workload was blocked while an unisolated namespace allowed it. |  |
| NET-02 | not assessed | No TLS or service mesh configuration in the demo scope. |  |
| SEC-01 | pass | No plain-text secret. Kubescape C-0012 passed. |  |
| SEC-02 | exception | Reads a Kubernetes Secret with secretKeyRef, not an external manager. Accepted until secrets-management-k8s is built. | EXC-2026-002 |
| SEC-03 | not assessed | Rotation process is outside the demo scope. |  |
| CI-01 | not assessed | No pipeline in the demo scope. |  |
| CI-02 | not assessed | No pipeline in the demo scope. |  |
| RT-01 | not assessed | No runtime detection in the demo scope. |  |
| RT-02 | not assessed | No runtime detection in the demo scope. |  |
| GOV-01 | not assessed | No ResourceQuota in the demo manifests. Namespace ResourceQuota admission enforcement was verified separately in the Phase 1 `kind` cluster (`docs/cluster-testing-plan.md`): pods without limits were rejected. |  |
| GOV-02 | not assessed | Exception register (`templates/exception-register.md`) is not instantiated in the demo scope; exceptions are recorded below. |  |

## Exceptions

| Exception ID | Criterion | Reason | Owner | Expiry (proposed) | Closes when |
|---|---|---|---|---|---|
| EXC-2026-001 | IMG-03 | The image is pinned by tag, not digest. The pipeline does not record digests yet. | Demo application team (example) | 2027-03-31 | The pipeline records and enforces image digests (`secure-cicd-pipeline`) |
| EXC-2026-002 | SEC-02 | The password comes from a Kubernetes Secret, not an external manager. | Demo application team (example) | 2027-06-30 | `secrets-management-k8s` provides External Secrets Operator for the namespace |

## Summary

- Criteria passed: 11
- Criteria failed: 0
- Criteria not assessed: 19
- Exceptions open: 2
- Overall decision: approved with conditions (two exceptions with expiry dates)

## Sign-off

| Role | Name | Date |
|---|---|---|
| Reviewer | Demo reviewer (example) | 2026-12-08 |
| Platform owner | Demo application team (example) | |
