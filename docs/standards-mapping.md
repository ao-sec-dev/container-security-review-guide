# Standards mapping

This document links each criterion in [criteria.md](criteria.md) to the public standards it comes from, and to the open-source checks that can verify it. It is the basis for the tests we run later.

## Rules

1. Every criterion maps to at least one public standard.
2. Every criterion marked **Automated** names an open-source check (a tool and a check or control ID).
3. A check ID is only listed after it has been confirmed in the tool's documentation. Before publishing, each ID must be run against a test manifest and shown to fail on a bad example and pass on a good one.
4. Readiness:
   - **Automated:** an open-source check covers the criterion.
   - **Partial:** a check covers part of it, or depends on the cloud provider.
   - **Manual:** only evidence or a person can verify it.

## Standards

| Short name | Standard | Publisher | Used for |
|---|---|---|---|
| CIS-K8s | CIS Kubernetes Benchmark | Center for Internet Security | Configuration of control plane, etcd, nodes, policies |
| NSA-CISA | Kubernetes Hardening Guidance | NSA and CISA | Authentication, network separation, pod security, logging |
| NIST-800-190 | Application Container Security Guide (SP 800-190, 2017) | NIST | Image, registry, orchestrator, container and host OS risks |
| PSS | Pod Security Standards (Privileged, Baseline, Restricted) | Kubernetes project | Pod-level security settings, enforced by Pod Security Admission |
| OWASP-K | OWASP Kubernetes Top 10 (2025) | OWASP | Risk categories K01 to K10 |
| ATT&CK-C | MITRE ATT&CK Matrix for Containers | MITRE | Adversary techniques used in detection |
| SLSA | Supply-chain Levels for Software Artifacts, v1.0 | OpenSSF | Provenance and build integrity for images |

Pin the exact version of each standard when the review is run. Record it in the review record.

## Open-source tools

| Tool | Used for | Project status | License |
|---|---|---|---|
| Kubescape | Controls grouped into frameworks (NSA, MITRE, CIS). Scans running clusters and manifests | CNCF Incubating (since January 2025) | Apache-2.0 |
| kube-linter | Manifest linting with default security checks | StackRox (Red Hat) | Apache-2.0 |
| kube-bench | Runs the CIS Kubernetes Benchmark checks on nodes and the control plane | Aqua Security | Apache-2.0 |
| Trivy | Image vulnerability scanning and secret scanning | Aqua Security | Apache-2.0 |
| Gitleaks | Secret scanning in repositories | Open source (`gitleaks/gitleaks`) | MIT (CLI) |
| Kyverno | Admission policies (implemented in `k8s-policy-as-code`) | CNCF Graduated (March 2026) | Apache-2.0 |
| Falco | Runtime detection (implemented in `runtime-detection-lab`) | CNCF Graduated (February 2024) | Apache-2.0 |
| Pod Security Admission | Enforces the Pod Security Standards | Built into Kubernetes | Apache-2.0 (Kubernetes) |
| Syft | Generates SBOMs (SPDX and CycloneDX) from images and filesystems | Anchore | Apache-2.0 |
| cosign | Signs images and verifies signatures and attestations | Sigstore (OpenSSF Graduated) | Apache-2.0 |
| Conftest | Runs Rego policies against structured files in CI (used in `secure-cicd-pipeline`) | Open Policy Agent project | Apache-2.0 |

Kubescape control IDs (`C-0001` and so on) come from its control library. They can change between releases, so the release used must be recorded.

## Mapping

Columns: **Standards** lists the references. **OWASP-K** is the matching 2025 risk. **Open-source check** names the tool and the check or control ID. **Readiness** is defined above.

| ID | Requirement | Standards | OWASP-K | Open-source check | Readiness |
|---|---|---|---|---|---|
| IMG-01 | Approved registries only | NIST-800-190 (registry); OWASP-K | K04 | Kubescape C-0001 (Forbidden Container Registries). Kyverno registry policy (planned) | Automated |
| IMG-02 | Images scanned before deployment; critical findings block | NIST-800-190 (image); OWASP-K | K07 | Trivy image scan in CI, failing on CRITICAL | Automated |
| IMG-03 | Minimal base image, pinned by digest | NIST-800-190 (image) | K07 | kube-linter `latest-tag` (floating tags). Digest pinning: no check yet | Partial |
| IMG-04 | Image does not require root | PSS (Restricted, `runAsNonRoot`); NSA-CISA; OWASP-K | K01 | kube-linter `run-as-non-root`; Kubescape C-0013 (Non-root containers) | Automated |
| IMG-05 | SBOM attached to every deployed image | NIST-800-190 (image); SLSA v1.0 (dependencies); OWASP-K | K07 | Syft generates the SBOM (SPDX or CycloneDX) in CI. `cosign verify-attestation` checks it is attached | Automated |
| IMG-06 | Image signed and verified before admission | SLSA v1.0 (authentic provenance); NIST-800-190 (registry); OWASP-K | K04 | Kubescape C-0236 (Verify image signature) and C-0237 (Check if signature exists). Kyverno `verifyImages` for enforcement (planned) | Automated |
| WL-01 | No privileged containers | PSS (Baseline); CIS-K8s; OWASP-K | K01 | kube-linter `privileged-container`; Kubescape C-0057 (NSA), C-0193, C-0213 | Automated |
| WL-02 | Privilege escalation disabled | PSS (Restricted); OWASP-K | K01 | kube-linter `privilege-escalation-container`; Kubescape C-0016 | Automated |
| WL-03 | Read-only root filesystem | NIST-800-190 (container); OWASP-K | K01 | kube-linter `no-read-only-root-fs`; Kubescape C-0017 | Automated |
| WL-04 | Drop `ALL` capabilities (additions justified) | PSS (Restricted, capabilities); OWASP-K | K01 | kube-linter `drop-net-raw-capability` (covers NET_RAW only); Kubescape C-0046, C-0200 | Partial |
| WL-05 | No host namespaces or host mounts | PSS (Baseline); CIS-K8s; NSA-CISA; OWASP-K | K01 | kube-linter `host-network`, `host-pid`, `host-ipc`, `sensitive-host-mounts`, `docker-sock`; Kubescape C-0038, C-0041, C-0045 | Automated |
| WL-06 | CPU and memory limits set | OWASP-K | K01 | kube-linter `unset-cpu-requirements`, `unset-memory-requirements`; Kubescape C-0009, C-0270, C-0271 | Automated |
| CL-01 | API server not open to the internet | CIS-K8s (control plane); NSA-CISA; OWASP-K | K06 | Kubescape C-0227 (EKS) and C-0247 (AKS) restrict control plane access; kube-bench control plane checks | Partial |
| CL-02 | Audit logs enabled and stored outside the cluster | CIS-K8s (control plane logging); NSA-CISA; OWASP-K | K10 | Kubescape C-0254 (AKS audit logs); kube-bench audit log checks. Storage outside the cluster needs evidence | Partial |
| CL-03 | Kubernetes version inside support window | OWASP-K | K07 | Kubescape C-0273 (Outdated Kubernetes version) | Automated |
| CL-04 | Secrets encrypted at rest | CIS-K8s (etcd); NIST-800-190 (secrets); OWASP-K | K03 | kube-bench encryption configuration checks; Kubescape C-0244 (AKS) | Partial |
| CL-05 | Node OS patched within the agreed window | NIST-800-190 (host OS); OWASP-K | K07 | No open-source check verifies patch level. Evidence from the node image and kubelet version | Manual |
| IAM-01 | RBAC follows least privilege | NSA-CISA (authorization); CIS-K8s (RBAC); OWASP-K | K02 | kube-linter `cluster-admin-role-binding`; Kubescape C-0035, C-0186, C-0187, C-0191, C-0015 | Automated |
| IAM-02 | Default service account not used; token auto-mount off | CIS-K8s (service accounts); OWASP-K | K09 | kube-linter `default-service-account`; Kubescape C-0189, C-0190, C-0034 | Automated |
| IAM-03 | Federated identity instead of static cloud keys | OWASP-K | K08 | Kubescape C-0225 covers dedicated service accounts only. Federation needs review | Manual |
| IAM-04 | Single sign-on with MFA to the orchestrator | NIST-800-190 (orchestrator authentication); OWASP-K | K09 | Identity provider evidence | Manual |
| NET-01 | Each namespace has a default-deny NetworkPolicy | NSA-CISA (network separation); OWASP-K | K05 | kube-linter `non-isolated-pod`; Kubescape C-0030 (NSA), C-0205, C-0206, C-0260 | Automated |
| NET-02 | Sensitive service-to-service traffic encrypted | NSA-CISA; OWASP-K | K05 | Kubescape C-0263 (ingress uses TLS) and C-0231 (TLS on load balancers). No open-source check for mTLS yet | Partial |
| SEC-01 | No secrets in repositories, manifests or images | NIST-800-190 (secrets not in images); OWASP-K | K03 | Gitleaks on repositories; Trivy secret scan on images; Kubescape C-0012; kube-linter `env-var-secret` | Automated |
| SEC-02 | Workloads read secrets from an external manager | NIST-800-190 (runtime injection); OWASP-K | K03 | Kubescape C-0234 (consider external secret storage) | Partial |
| SEC-03 | Rotation documented and tested | OWASP-K | K03 | No open-source check | Manual |
| CI-01 | Manifests and IaC checked by a policy engine before deployment | OWASP-K; NIST-800-190 (orchestrator) | K04 | Kubescape CLI scan of YAML in CI; kube-linter lint; Conftest policies in `secure-cicd-pipeline`; Kyverno CLI in `k8s-policy-as-code` | Automated |
| CI-02 | No manual changes to production | OWASP-K (audit) | K10 | Audit log evidence. Pipeline configuration review | Manual |
| RT-01 | Runtime detection deployed; alerts reach an owner | OWASP-K; ATT&CK-C (Execution, Escape to Host) | K10 | Falco rules in `runtime-detection-lab`. Deployment and alert routing need evidence | Automated |
| RT-02 | Incident runbook exists and was exercised | OWASP-K | K10 | Runbook in `runtime-detection-lab`. Exercise evidence needed | Manual |
| GOV-01 | Teams in separate namespaces with quotas | NSA-CISA (namespace separation); OWASP-K | K04 | Kubescape C-0212 (default namespace not used). Quota check is a manual `kubectl` review | Partial |
| GOV-02 | Exceptions have owner, reason and expiry | None (internal process) | None | Exception register | Manual |

## Summary

| Readiness | Count | Criteria |
|---|---|---|
| Automated | 17 | IMG-01, IMG-02, IMG-04, IMG-05, IMG-06, WL-01, WL-02, WL-03, WL-05, WL-06, CL-03, IAM-01, IAM-02, NET-01, SEC-01, CI-01, RT-01 |
| Partial | 8 | IMG-03, WL-04, CL-01, CL-02, CL-04, NET-02, SEC-02, GOV-01 |
| Manual | 7 | CL-05, IAM-03, IAM-04, SEC-03, CI-02, RT-02, GOV-02 |

## Gaps to close later

- **Digest pinning (IMG-03):** no open-source check in the list yet. A Kyverno rule in `k8s-policy-as-code` can cover it.
- **mTLS (NET-02):** a check against the service mesh configuration is needed.
- **Quotas (GOV-01):** a Kubescape control or a Kyverno rule can check `ResourceQuota` objects.
- **Patch level (CL-05):** the manual evidence stays. An inventory check against the node image list is a possible addition.
- **Build provenance (SLSA):** no criterion yet. Deferred by ADR 0003. Add it when the build platform can produce signed provenance.

## Verification status

Manifest-level checks in `examples/manifests/` (`IMG-03`, `IMG-04`, `WL-01` to `WL-06`, `IAM-01`, `IAM-02`, `NET-01`, `SEC-01`) have been run against good and bad test manifests with `kube-linter 0.8.3` and `Kubescape 4.0.21` (NSA framework). See [examples/manifests/README.md](../examples/manifests/README.md) for the recorded results, and `.github/workflows/ci.yml` for the automated CI runs.

Criteria that depend on a CI pipeline, container registry, running cluster, or runtime daemon (`IMG-01`, `IMG-02`, `IMG-05`, `IMG-06`, `CL-03`, `CI-01`, `RT-01`) are verified in their respective portfolio repositories (`secure-cicd-pipeline`, `k8s-policy-as-code`, `terraform-secure-eks`, `runtime-detection-lab`).
