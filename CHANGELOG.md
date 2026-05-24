# CHANGELOG

All notable changes to ClearanceCrypt are documented here.

---

## [2.4.1] - 2026-05-09

- Fixed a regression in the SF-312 record generation that was occasionally stamping the wrong originating agency code on documents ingested via the DISS integration (#1337). Not sure how this slipped through but it's been causing headaches for at least two agencies.
- Hardened the cryptographic audit trail signing to reject malformed chain-of-custody entries instead of silently passing them through — this was always the intended behavior, just never enforced (#1421).
- Performance improvements.

---

## [2.4.0] - 2026-03-14

- Overhauled the mandatory declassification review scheduler to properly account for EO 13526 Section 3.3 exemptions, which were being treated as standard 25-year rollovers when they absolutely should not have been (#892). This was the big one.
- Added configurable routing rules so agencies can define their own review pipeline stages without me having to do a custom deploy every time someone has a unique clearance tier workflow.
- Improved metadata ingestion throughput — bulk imports that used to timeout on anything over ~80k records should be fine now (#901).
- Minor fixes.

---

## [2.3.2] - 2025-11-30

- Patched an edge case in the audit trail verifier where records with dual-origin classification markings (e.g. documents jointly classified under two separate original classification authorities) would fail signature validation on the second review pass (#441). Honestly took way too long to track down.
- Updated the DISS sync interval logic so it backs off gracefully during DISS maintenance windows instead of hammering the endpoint and filling up the error logs.

---

## [2.3.0] - 2025-10-02

- Initial support for batch declassification review routing — you can now queue up entire record groups against a single review panel assignment instead of routing document by document. Should make a meaningful dent in backlog processing for larger installations.
- Reworked the SF-312 handling record template engine to support the revised formatting guidance that came out earlier this year. Old templates still work but will log a deprecation warning.
- Performance improvements.