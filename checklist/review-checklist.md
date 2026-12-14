# Container platform review checklist

Use one line per criterion. Each item has the criterion ID from `docs/criteria.md`. Record the result as one of: `pass`, `fail`, `exception` (with the exception ID), `not applicable` (with the reason), or `not assessed` (out of scope for this review, with the reason).

Type: **A** = automated check, **M** = manual inspection, **E** = evidence from the owner.

Review record: `templates/review-record.md`. Findings: `templates/finding.md`.

## Images and supply chain

- [ ] IMG-01 (A) Images come only from approved registries.
- [ ] IMG-02 (A) Images are scanned before deployment; critical findings block the deployment.
- [ ] IMG-03 (A/M) Base images are minimal and pinned by digest.
- [ ] IMG-04 (A) Images do not require running as root.
- [ ] IMG-05 (A) Every deployed image has an SBOM (SPDX or CycloneDX) attached.
- [ ] IMG-06 (A) Every image is signed, and the signature is verified before admission.

## Workloads

- [ ] WL-01 (A) No privileged containers without a recorded exception.
- [ ] WL-02 (A) `allowPrivilegeEscalation` is `false`.
- [ ] WL-03 (A) Root filesystem is read-only, or an exception is recorded.
- [ ] WL-04 (A) Drop `ALL` Linux capabilities (`capabilities.drop: ["ALL"]`); any added capability is justified.
- [ ] WL-05 (A) No `hostPath`, `hostNetwork`, `hostPID` or `hostIPC` without approval.
- [ ] WL-06 (A) CPU and memory limits are set on every container.

## Cluster configuration

- [ ] CL-01 (E) API server is not open to the internet, or source addresses are restricted.
- [ ] CL-02 (E) Audit logs are enabled and stored outside the cluster.
- [ ] CL-03 (E) Kubernetes version is inside the vendor support window.
- [ ] CL-04 (E) Secrets are encrypted at rest in etcd.
- [ ] CL-05 (E) Node operating systems are patched within the agreed window.

## Identity and access

- [ ] IAM-01 (A/M) RBAC follows least privilege; no `cluster-admin` binding without approval.
- [ ] IAM-02 (A) Workloads do not use the default service account; token auto-mount is off where not needed.
- [ ] IAM-03 (M) Workloads use federated identity, not static cloud keys.
- [ ] IAM-04 (E) People access the cluster through single sign-on with multi-factor authentication.

## Network

- [ ] NET-01 (A) Each namespace has a default-deny NetworkPolicy.
- [ ] NET-02 (M/E) Sensitive service-to-service traffic is encrypted (for example mTLS).

## Secrets

- [ ] SEC-01 (A) No secrets in manifests, images or environment files in any repository.
- [ ] SEC-02 (M) Workloads read secrets from an external secret manager.
- [ ] SEC-03 (E) Secret rotation is documented and has been tested.

## Delivery pipeline

- [ ] CI-01 (A) Manifests and infrastructure code are checked by a policy engine before deployment.
- [ ] CI-02 (E) Production changes go through the pipeline; no manual `kubectl apply` to production.

## Runtime and response

- [ ] RT-01 (E) Runtime detection is deployed and its alerts reach an on-call owner.
- [ ] RT-02 (E) A container incident runbook exists and has been exercised.

## Governance

- [ ] GOV-01 (A/M) Teams work in separate namespaces with resource quotas.
- [ ] GOV-02 (E) Every exception has an owner, a reason and an expiry date.
