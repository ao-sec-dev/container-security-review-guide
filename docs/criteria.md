# Criteria: container platform security review

This document defines what a Kubernetes container platform must meet before a security review passes. Each criterion has an ID, a requirement, the way it is verified, and its reference.

## Scope

- Kubernetes clusters running containerized workloads (managed or self-managed).
- The image supply chain, from build to registry.
- The deployment path, from the CI/CD pipeline to the cluster.

Out of scope: application code vulnerabilities (covered by SAST and DAST) and physical security.

## How criteria are verified

| Type | Meaning |
|---|---|
| Automated | A policy engine, scanner or pipeline gate checks it. The result is recorded. |
| Manual | The reviewer inspects the configuration. |
| Evidence | The owner provides an artifact (export, screenshot, report) that the reviewer checks. |

## Criteria

### Images and supply chain

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| IMG-01 | Images come only from approved registries. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| IMG-02 | Images are scanned for known vulnerabilities before deployment. Critical findings block the deployment. | Automated (CI gate) | Vendor scanner output |
| IMG-03 | Base images are minimal and pinned by digest, not only by tag. | Automated and manual | Container image hardening guidance |
| IMG-04 | Images do not require running as root. | Automated (admission policy) | CIS Docker Benchmark |
| IMG-05 | Every deployed image has an SBOM in SPDX or CycloneDX, generated at build time and attached to the image. | Automated (CI gate) | NIST SP 800-190 (image); SLSA v1.0 (record dependencies) |
| IMG-06 | Every image is signed, and the signature is verified before the image is admitted to the cluster. | Automated (admission policy) | SLSA v1.0 (authentic provenance); NIST SP 800-190 (registry and image integrity) |

### Workloads

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| WL-01 | No privileged containers, unless an exception is recorded. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| WL-02 | Privilege escalation is disabled (`allowPrivilegeEscalation: false`). | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| WL-03 | The root filesystem is read-only, unless an exception is recorded. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| WL-04 | Drop `ALL` Linux capabilities (`capabilities.drop: ["ALL"]`); any capability explicitly added back is justified. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| WL-05 | No `hostPath`, `hostNetwork`, `hostPID` or `hostIPC`, unless approved. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| WL-06 | Every container sets CPU and memory limits. | Automated (admission policy) | Kubernetes resource management |

### Cluster configuration

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| CL-01 | The API server is not open to the internet, or access is restricted by source address. | Evidence | CIS Kubernetes Benchmark, Control Plane |
| CL-02 | Audit logging is enabled and stored outside the cluster. | Evidence | CIS Kubernetes Benchmark, Control Plane |
| CL-03 | The Kubernetes version is inside the vendor support window. | Evidence | Vendor support policy |
| CL-04 | Secrets are encrypted at rest in etcd. | Evidence | CIS Kubernetes Benchmark, etcd |
| CL-05 | Node operating systems are patched within the agreed window. | Evidence | Internal patch policy |

### Identity and access

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| IAM-01 | RBAC follows least privilege. No `cluster-admin` binding for workloads, and for people only with approval. | Automated and manual | CIS Kubernetes Benchmark, Policies |
| IAM-02 | Workloads do not use the default service account, and token auto-mount is disabled when the workload does not call the API. | Automated (admission policy) | CIS Kubernetes Benchmark, Policies |
| IAM-03 | Workloads reach cloud APIs through federated identity (for example IRSA or OIDC), not static keys. | Manual | Cloud provider identity guidance |
| IAM-04 | People reach the cluster through single sign-on with multi-factor authentication. | Evidence | Identity provider configuration |

### Network

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| NET-01 | Each namespace has a default-deny NetworkPolicy. | Automated (admission or audit policy) | CIS Kubernetes Benchmark, Policies |
| NET-02 | Service-to-service traffic is encrypted where the data is sensitive (for example mTLS in the service mesh). | Manual and evidence | Service mesh configuration |

### Secrets

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| SEC-01 | No secrets in manifests, images, or environment files in any repository. | Automated (secret scanning) | Repository secret scanning |
| SEC-02 | Workloads read secrets from an external secret manager. | Manual | Secret management design |
| SEC-03 | Secret rotation is documented and has been tested. | Evidence | Internal rotation runbook |

### Delivery pipeline

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| CI-01 | Manifests and infrastructure code are checked by a policy engine before deployment. | Automated (pipeline gate) | Policy as code |
| CI-02 | Production changes go through the pipeline. No manual `kubectl apply` to production. | Evidence | Pipeline and audit logs |

### Runtime and response

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| RT-01 | Runtime threat detection is deployed and its alerts reach an on-call owner. | Evidence | Runtime detection tool configuration |
| RT-02 | An incident runbook exists for container compromise, and it has been exercised. | Evidence | Incident response plan |

### Governance

| ID | Requirement | Verification | Reference |
|---|---|---|---|
| GOV-01 | Teams work in separate namespaces with resource quotas. | Automated and manual | Kubernetes multi-tenancy guidance |
| GOV-02 | Every exception to a criterion has an owner, a reason and an expiry date. | Evidence | Exception register |

## Notes on references

The CIS references point to the benchmark area, not to a specific control number. Before publishing, check each area against the benchmark version the review uses, and record that version in the review record (`templates/review-record.md`).
