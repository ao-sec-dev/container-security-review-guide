# Exception register

Use this register to track every approved exception to a criterion in `docs/criteria.md` (required by `GOV-02`).

Rules:

- Every exception must have an **Owner**, a **Reason**, **Compensating controls**, and an **Expiry date**.
- Exceptions are temporary. When an exception expires, it must be closed (criterion met) or explicitly renewed with updated approval.
- Record the Exception ID in the corresponding `templates/review-record.md` and `templates/finding.md`.

| Field | Value |
|---|---|
| Platform name | |
| Register owner | |
| Last reviewed | |

## Exceptions

Status values: `active`, `expired`, `closed`.

| Exception ID | Review ID | Criterion ID | Scope | Reason | Compensating controls | Owner | Approved by | Approval date | Expiry date | Status | Closes when |
|---|---|---|---|---|---|---|---|---|---|---|---|
| EXC-YYYY-NNN | REV-YYYY-NNN | | | | | | | | | active | |
