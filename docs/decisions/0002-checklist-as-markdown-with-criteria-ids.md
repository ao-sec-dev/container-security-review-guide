# 0002. Keep the checklist as Markdown, with criteria IDs

Status: accepted

## Context

The review needs a checklist that people can fill in during a review, that can be read in a pull request, and that links to the automated checks in other projects of this portfolio.

## Options considered

1. **Spreadsheet.** Easy to fill in, but it does not version well and cannot be reviewed like code.
2. **Web form or dedicated tool.** Good for teams with a compliance tool. It adds a dependency and a service to run, which this guide does not need.
3. **Markdown checklist with criteria IDs.** It versions with Git, reads anywhere, and each item uses the same ID as `docs/criteria.md`. Automated checks in `k8s-policy-as-code` can reference the same IDs.

## Decision

Use option 3. The checklist is `checklist/review-checklist.md`. Each item carries its criterion ID, and the review record in `templates/review-record.md` refers to those IDs.

## Consequences

- A criterion ID is never reused. If a criterion changes, it gets a new ID and the old one is marked as retired.
- Some items need a human, so the checklist cannot be fully automated. Automated items are marked as such.
- Reviews are stored as files in the team's repo, which keeps the history of decisions.
