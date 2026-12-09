# Assurance update — 2026-12-08

Review date: 2026-12-08

Categories exercised since the 2026-09-27 update, with status carried against the
[current-profile evidence matrix](nist-csf-2-current-profile.md). Supporting evidence is retained in
the restricted record and is available under an appropriate confidentiality process.

| Function / category | Status | Review scope (outcome level only) |
| --- | --- | --- |
| GV.SC Cybersecurity Supply Chain Risk Management | IMPLEMENTED — VALIDATION CONTINUING | A provider licensing registry keeps a third-party data provider disabled until its licensing review is recorded; release requires an authorized administrator with a second factor and a written authorization reference. An automated database test covers the hold. |
| PR.AA Identity Management, Authentication, Access Control | IMPLEMENTED — VALIDATION CONTINUING | Exposure of privileged database functions was reviewed against least privilege: they are not executable by unauthenticated or public roles, and those reachable by signed-in users check their caller. An automated test enforces this on every change. |
| PR.DS Data Security | IMPLEMENTED — VALIDATION CONTINUING | Customer-initiated erasure of case data operates under the owning organization's approval policy, in bounded audited steps, with authorization and second-factor checks, and refuses cases that are open or held. Provider queries are recorded without their results. |
| PR.PS Platform Security | IMPLEMENTED — VALIDATION CONTINUING | Source-control protection requires passing automated checks before merge. Lint, the full automated test suite and a production build run on every change; every database migration is replayed into a throwaway local database and the database test suite is run on every change. |
| PR.IR Technology Infrastructure Resilience | IMPLEMENTED — VALIDATION CONTINUING | A scheduled weekly check verifies that recovery-related execution switches remain fail-closed in committed configuration and that focused recovery failure contracts pass. |
| DE.CM Continuous Monitoring | PARTIALLY IMPLEMENTED | The operational alert worker reports its own failure rather than failing silently. |

## Aggregate verification result

On 2026-12-08 the full automated unit and integration suite was executed against the current
mainline source: 468 test files, 4,724 tests, all passing. The weekly recovery-assurance check was
executed the same day and passed. Full logs are restricted.

No change to published category status resulted from this review. Nothing in this update
represents operation of any control beyond what the
[current-profile evidence matrix](nist-csf-2-current-profile.md) already states.

Status definitions are given in the [repository README](../README.md). This record states review
scope and outcome status only, consistent with the
[assurance and disclosure boundary](assurance-boundary.md).
