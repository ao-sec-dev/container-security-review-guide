# Demo platform: worked review

This example shows the review process from start to finish on a small, generic workload. It uses two versions of the same Deployment:

- `insecure/app.yaml`: a Deployment with common mistakes (privileged, root, host network, `latest` tag, plain-text secret, no limits, no network policy).
- `hardened/app.yaml`: the same workload with the fixes applied, plus a service account and a default-deny network policy.

Nothing here is a real environment. Names, namespaces and values are examples.

## Scope of this demo

The manifest results in `results/` were produced without a live cluster. This means:

- Criteria about manifests and workloads (IMG, WL, IAM-02, NET-01, SEC-01, GOV-01) can be checked from the manifests alone.
- Criteria about the running cluster (CL-*), identity provider (IAM-04), secret rotation (SEC-03) and runtime detection (RT-*) stay **not assessed** in the review records, with the reason.

## Live cluster validation (Phase 1)

A later Phase 1 lab run, on a local `kind` cluster with Calico (see [docs/cluster-testing-plan.md](../../docs/cluster-testing-plan.md)), added cluster evidence to the same review records. It does not change the manifest results; it confirms that the controls behave as described when enforced:

- Pod Security Admission `restricted` rejects the insecure workload and admits the hardened one (IMG-04, WL-01, WL-02, WL-04, WL-05).
- Calico enforces the default-deny NetworkPolicy and blocks traffic to the workload (NET-01).
- A namespace ResourceQuota rejects pods without limits (GOV-01).
- The hardened workload runs with a read-only root filesystem as a non-root user (WL-03).

The raw lab output stays in `.local-lab/` (gitignored); the conclusions are cited in `review/findings/F-2026-010-net-01.md` and in both review records.

## How to reproduce it

Tools used (all open source):

| Tool | Version used | Command |
|---|---|---|
| kube-linter | 0.8.3 | `kube-linter lint examples/demo-platform/insecure` |
| Kubescape | 4.0.21 | `kubescape scan framework nsa examples/demo-platform/insecure` |

Outputs are saved in `results/`. Run the same commands on `hardened/` to compare.

## Files

- `results/`: tool output for each version.
- `review/review-record-insecure.md`: the review of the insecure version. 12 criteria fail, each with a finding.
- `review/review-record-hardened.md`: the review of the hardened version. 11 criteria pass, two are accepted as exceptions with expiry dates, and 19 are not assessed in this scope.
- `review/findings/`: one finding per failed criterion. Findings for fixed criteria are marked resolved, and the two exceptions are marked accepted.

## Result

The same manifest-level checks give a Kubescape compliance score of 45 for the insecure version and 100 for the hardened version (NSA framework). The score is a measure of this scan only. It does not replace the review, because 19 criteria are outside the scope of a manifest scan.
