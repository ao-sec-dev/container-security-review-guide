# Traceability: criteria to portfolio repositories

This matrix shows which repository implements each criterion, and what artifact will do it. It lets a reviewer see, for any criterion, where it is defined, where it is enforced, and what is still missing.

Status:

- **Implemented:** the artifact exists in the repository.
- **Planned:** the artifact is designed, but the repository is not built yet.
- **Gap:** no repository covers the criterion yet.
- **Out of scope:** the criterion depends on something outside these repositories.

## Matrix

| ID | Criterion | Implemented in | Planned artifact | Status |
|---|---|---|---|---|
| IMG-01 | Approved registries only | `k8s-policy-as-code` | `policies/kyverno/restrict-registries` | Planned |
| IMG-02 | Vulnerability scan blocks deployment | `secure-cicd-pipeline` | CI job with Trivy, failing on CRITICAL | Planned |
| IMG-03 | Base image pinned by digest | `k8s-policy-as-code` | `policies/kyverno/require-digest`. No open-source check yet | Planned (partial) |
| IMG-04 | Image does not require root | `k8s-policy-as-code` | `policies/kyverno/require-non-root` | Planned |
| IMG-05 | SBOM attached to every image | `secure-cicd-pipeline` | CI step with Syft, attested with cosign | Planned |
| IMG-06 | Image signed and verified before admission | `secure-cicd-pipeline` (sign), `k8s-policy-as-code` (verify) | CI signing step; `policies/kyverno/verify-image-signatures` | Planned |
| WL-01 | No privileged containers | `k8s-policy-as-code` | `policies/kyverno/disallow-privileged` | Planned |
| WL-02 | Privilege escalation disabled | `k8s-policy-as-code` | `policies/kyverno/disallow-privilege-escalation` | Planned |
| WL-03 | Read-only root filesystem | `k8s-policy-as-code` | `policies/kyverno/require-read-only-rootfs` | Planned |
| WL-04 | Capabilities dropped | `k8s-policy-as-code` | `policies/kyverno/drop-capabilities` | Planned |
| WL-05 | No host namespaces or host mounts | `k8s-policy-as-code` | `policies/kyverno/disallow-host-namespaces-and-mounts` | Planned |
| WL-06 | CPU and memory limits set | `k8s-policy-as-code` | `policies/kyverno/require-resource-limits` | Planned |
| CL-01 | API server not open to the internet | `terraform-secure-eks` | `modules/eks`: private endpoint, restricted source ranges | Planned |
| CL-02 | Audit logs stored outside the cluster | `terraform-secure-eks` | `modules/eks`: control plane logging to CloudWatch | Planned |
| CL-03 | Kubernetes version in support window | `terraform-secure-eks` | `modules/eks`: pinned version variable. Support status checked by a person | Planned (manual) |
| CL-04 | Secrets encrypted at rest | `terraform-secure-eks` | `modules/eks`: KMS key for secrets encryption | Planned |
| CL-05 | Node OS patched | `terraform-secure-eks` | `modules/eks`: managed node groups with an update policy. Evidence only | Planned (manual) |
| IAM-01 | RBAC follows least privilege | `terraform-secure-eks` | `modules/eks`: access entries with least-privilege roles | Planned |
| IAM-02 | Default service account not used | `k8s-policy-as-code` | `policies/kyverno/disable-automount-service-account-token` | Planned |
| IAM-03 | Federated identity, not static keys | `terraform-secure-eks` | `modules/eks`: OIDC provider for IAM roles for service accounts | Planned |
| IAM-04 | SSO with MFA to the orchestrator | Identity provider | Not in these repositories | Out of scope |
| NET-01 | Default-deny NetworkPolicy per namespace | `k8s-policy-as-code`, `terraform-secure-eks` | `policies/kyverno/generate-default-deny-networkpolicy`; `modules/eks`: network policy enabled in the VPC CNI | Planned |
| NET-02 | Encrypted service-to-service traffic | None yet | A mesh or mTLS example would be needed | Gap |
| SEC-01 | No secrets in repositories or images | `secure-cicd-pipeline` | CI job with Gitleaks and a Trivy secret scan | Planned |
| SEC-02 | Workloads read secrets from an external manager | `secrets-management-k8s` | `deploy/`: External Secrets Operator manifests; `examples/`: hardened consumer | Implemented |
| SEC-03 | Rotation documented and tested | `secrets-management-k8s` | `docs/rotation.md`, `docs/rotation-test-record.md` | Implemented |
| CI-01 | Manifests checked before deployment | `secure-cicd-pipeline` | CI gate: kube-linter and Kubescape scans, plus Conftest policies in `policies/` ([ADR 0001](https://github.com/ao-sec-dev/secure-cicd-pipeline/blob/main/docs/decisions/0001-use-conftest-for-ci-policy-checks.md)) | Planned |
| CI-02 | No manual production changes | `secure-cicd-pipeline` | Deploy job limited to a protected environment | Planned |
| RT-01 | Runtime detection with alerts routed to an owner | `runtime-detection-lab` | `rules/`: Falco rules and an alert routing example | Planned |
| RT-02 | Incident runbook exercised | `runtime-detection-lab` | `runbooks/`: incident runbook and exercise record | Planned |
| GOV-01 | Namespaces with resource quotas | `k8s-policy-as-code` | `policies/kyverno/generate-resource-quota` | Planned |
| GOV-02 | Exceptions with owner, reason and expiry | `container-security-review-guide` | `templates/exception-register.md` | Implemented |

## Summary

| Repository | Criteria implemented (or planned) |
|---|---|
| `k8s-policy-as-code` | 13: IMG-01, IMG-03, IMG-04, IMG-06 (verify), WL-01 to WL-06, IAM-02, NET-01 (part), GOV-01 |
| `terraform-secure-eks` | 8: CL-01 to CL-05, IAM-01, IAM-03, NET-01 (part) |
| `secure-cicd-pipeline` | 6: IMG-02, IMG-05, IMG-06 (sign), SEC-01, CI-01, CI-02 |
| `secrets-management-k8s` | 2: SEC-02, SEC-03 |
| `runtime-detection-lab` | 2: RT-01, RT-02 |
| `container-security-review-guide` | Defines all 32 criteria. Implements `GOV-02` (`templates/exception-register.md`) |
| `legacy-to-cloud-migration` | No criterion implemented directly. Uses the criteria as acceptance gates for the target platform |

## Gaps and decisions

1. **NET-02 (mTLS):** no repository covers it. Options: a new example in `terraform-secure-eks` with a service mesh, or a note that this criterion is out of scope for the portfolio.
2. **GOV-02 (exceptions):** `templates/exception-register.md` provides the exception register template for reviews.
3. **IAM-04 (SSO with MFA):** the identity provider is outside the repositories. Keep it as evidence in the review.
4. **Policy tool in CI (CI-01): resolved.** `secure-cicd-pipeline` uses Conftest, as planned in `PORTFOLIO-PLAN.md`. Conftest runs Rego on the Open Policy Agent engine, so OPA is used in CI. The decision is recorded in that repository's ADR 0001. Admission policies use Kyverno, and OPA is not deployed in the cluster. This guide contains no policy code.
5. **Migration repository:** it applies IAM-03, CI-02 and CL-04 as acceptance gates when workloads move to the target platform.

## How to keep this current

When a criterion or a repository changes, update the matrix in the same commit. Each row lists the primary repository (or repositories when a control spans build/CI and cluster admission or infrastructure, as with `IMG-06` and `NET-01`), and the summary counts must match the table.
