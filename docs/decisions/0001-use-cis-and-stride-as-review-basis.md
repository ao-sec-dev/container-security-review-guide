# 0001. Use CIS Benchmarks and STRIDE as the basis of the review

Status: accepted

## Context

A container security review needs a reference that a reviewer and a platform team can both check against. Without one, the review depends on the reviewer's experience, and two reviews of the same platform can reach different results.

## Options considered

1. **Custom checklist only.** Easy to write, but hard to defend. Nobody outside the team can check it against a public standard.
2. **CIS Kubernetes and CIS Docker Benchmarks only.** Well known and widely accepted. They list configuration checks but do not describe threats or trust boundaries.
3. **CIS Benchmarks for configuration, plus STRIDE for threats.** The benchmarks give concrete checks. STRIDE shows where an attacker could act and why each check matters.

## Decision

Use option 3:

- `docs/criteria.md` maps each criterion to a CIS Benchmark area.
- `threat-model/stride.md` describes the platform's components and trust boundaries and applies STRIDE to them.
- Each criterion keeps its ID, so a finding in a review can point to one criterion.

## Consequences

- Reviews are repeatable: the same criteria apply to any platform.
- The CIS mapping must be re-checked when the benchmark version changes. The review record stores the version used.
- The guide does not replace a full penetration test or an application security review.
