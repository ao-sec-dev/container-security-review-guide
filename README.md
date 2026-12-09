# container-security-review-guide

A checklist, threat model and review templates for security reviews of Kubernetes container platforms. It has no code. Each criterion can be checked by hand or by a policy engine.

## Problem

Container platform reviews often depend on the reviewer's experience. Two reviews of the same platform can reach different results, and the findings are hard to compare or repeat. This guide gives a shared set of criteria, a threat model, and templates for recording results.

## Architecture

The reviewed platform is described in [docs/architecture.md](docs/architecture.md). The threat model is in [threat-model/stride.md](threat-model/stride.md).

## Key decisions

- [0001](docs/decisions/0001-use-cis-and-stride-as-review-basis.md): use CIS Benchmarks for configuration checks and STRIDE for threats.
- [0002](docs/decisions/0002-checklist-as-markdown-with-criteria-ids.md): keep the checklist as Markdown with criteria IDs.
- [0003](docs/decisions/0003-require-sbom-and-verified-image-signatures.md): require an SBOM and verified image signatures.

## Security criteria

Thirty-two criteria in nine areas: images, workloads, cluster configuration, identity and access, network, secrets, delivery pipeline, runtime response, and governance. Each has an ID, a requirement, a verification type and a reference. See [docs/criteria.md](docs/criteria.md).

Each criterion is also traced to the portfolio repository that implements it. See [docs/traceability.md](docs/traceability.md).

Each criterion is mapped to public standards (CIS, NSA-CISA, NIST SP 800-190, Pod Security Standards, OWASP Kubernetes Top 10 and MITRE ATT&CK) and to open-source checks that can verify it. See [docs/standards-mapping.md](docs/standards-mapping.md).

## How to use it

1. Copy `templates/review-record.md` for the review.
2. Work through [checklist/review-checklist.md](checklist/review-checklist.md) and mark each criterion as pass, fail, exception, or not applicable.
3. For each failure, open a finding from `templates/finding.md`.
4. Record the overall decision in the review record.

Use the criteria IDs in the review record, so results can be compared between reviews.

## Benchmark version

The CIS references point to benchmark areas. Record the benchmark version used in each review.

## Status

Work in progress. The diagram in `docs/images/` is pending.

## License

Pending.
