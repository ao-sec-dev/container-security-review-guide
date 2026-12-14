# Review record: demo platform, insecure version

| Field | Value |
|---|---|
| Platform name | Demo platform (generic example) |
| Review ID | REV-2026-001-insecure |
| Date | 2026-12-08 |
| Reviewer | Demo reviewer (example) |
| Platform owner | Demo application team (example) |
| Kubernetes version | Not applicable (manifest-only review) |
| Benchmark version used (CIS) | Not run. Kubescape NSA framework used instead |
| Scope | `examples/demo-platform/insecure/app.yaml` |
| Out of scope | Running cluster, CI pipeline, identity provider, runtime detection |

Tools and versions: kube-linter 0.8.3, Kubescape 4.0.21 (NSA framework). Outputs in `results/`.

## Results by criterion

Result values: `pass`, `fail`, `exception`, `not applicable`, `not assessed`. Findings are in `findings/`.

| ID | Result | Evidence or reason | Finding ID |
|---|---|---|---|
| IMG-01 | not assessed | No registry allowlist in the demo scope. Image is nginx:latest from a public registry. | |
| IMG-02 | not assessed | No CI pipeline in the demo scope. Image scan with Trivy not run. | |
| IMG-03 | fail | latest tag (kube-linter latest-tag) | F-2026-001 |
| IMG-04 | fail | runAsUser 0; Kubescape C-0013 failed. Rejected by PSA `restricted` in Phase 1 `kind` cluster (`docs/cluster-testing-plan.md`). | F-2026-002 |
| IMG-05 | not assessed | No SBOM in the demo scope. | |
| IMG-06 | not assessed | No image signing in the demo scope. | |
| WL-01 | fail | privileged: true (kube-linter; Kubescape C-0057). Rejected by PSA `restricted` in Phase 1 `kind` cluster. | F-2026-003 |
| WL-02 | fail | allowPrivilegeEscalation not false (kube-linter; Kubescape C-0016). Rejected by PSA `restricted` in Phase 1 `kind` cluster. | F-2026-004 |
| WL-03 | fail | Root filesystem writable (kube-linter; Kubescape C-0017) | F-2026-005 |
| WL-04 | fail | Capabilities not dropped (manual; Kubescape C-0046 passed, partial coverage). Rejected by PSA `restricted` in Phase 1 `kind` cluster. | F-2026-006 |
| WL-05 | fail | hostNetwork true (kube-linter; Kubescape C-0041). Rejected by PSA `restricted` in Phase 1 `kind` cluster. | F-2026-007 |
| WL-06 | fail | No CPU or memory limits (kube-linter; Kubescape C-0270, C-0271) | F-2026-008 |
| CL-01 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. | |
| CL-02 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. | |
| CL-03 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. | |
| CL-04 | not assessed | Cluster-level. Phase 2/3 in `docs/cluster-testing-plan.md`; out of scope for this review. | |
| CL-05 | not assessed | Node patching is outside the demo scope. | |
| IAM-01 | pass | No RBAC bindings in the manifests; Kubescape C-0035 (Administrative Roles) passed. | |
| IAM-02 | fail | Default service account; token auto-mount not disabled (Kubescape C-0034) | F-2026-009 |
| IAM-03 | not assessed | No cloud identity configuration in the demo scope. | |
| IAM-04 | not assessed | Identity provider is outside the demo scope. | |
| NET-01 | fail | No NetworkPolicy in the namespace (Kubescape C-0030) | F-2026-010 |
| NET-02 | not assessed | No TLS or service mesh configuration in the demo scope. | |
| SEC-01 | fail | Plain-text password in the manifest (Kubescape C-0012) | F-2026-011 |
| SEC-02 | fail | Secret not read from an external manager (manual) | F-2026-012 |
| SEC-03 | not assessed | Rotation process is outside the demo scope. | |
| CI-01 | not assessed | No pipeline in the demo scope. The same tools were run by hand. | |
| CI-02 | not assessed | No pipeline in the demo scope. | |
| RT-01 | not assessed | No runtime detection in the demo scope. | |
| RT-02 | not assessed | No runtime detection in the demo scope. | |
| GOV-01 | not assessed | No ResourceQuota in the demo manifests. Must be checked in the cluster. | |
| GOV-02 | not assessed | No exception register in the demo scope. | |

## Summary

- Criteria passed: 1
- Criteria failed: 12
- Criteria not assessed: 19
- Exceptions open: 0
- Overall decision: not approved

## Sign-off

| Role | Name | Date |
|---|---|---|
| Reviewer | Demo reviewer (example) | 2026-12-08 |
| Platform owner | Demo application team (example) | |
