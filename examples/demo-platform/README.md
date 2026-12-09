# Demo platform: worked review

This example shows the review process from start to finish on a small, generic workload. It uses two versions of the same Deployment:

- `insecure/app.yaml`: a Deployment with common mistakes (privileged, root, host network, `latest` tag, plain-text secret, no limits, no network policy).
- `hardened/app.yaml`: the same workload with the fixes applied, plus a service account and a default-deny network policy.

Nothing here is a real environment. Names, namespaces and values are examples.

## Scope of this demo

The demo checks manifests only. No live cluster was used. This means:

- Criteria about manifests and workloads (IMG, WL, IAM-02, NET-01, SEC-01, GOV-01) can be checked.
- Criteria about the running cluster (CL-*), identity provider (IAM-04), secret rotation (SEC-03) and runtime detection (RT-*) are marked **not assessed** in the review record, with the reason.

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
