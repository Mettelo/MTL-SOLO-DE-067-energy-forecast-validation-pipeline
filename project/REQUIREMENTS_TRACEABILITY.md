# Requirements traceability — MTL-SOLO-DE-067

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Freeze input versions and month with complete published horizon. Verify national demand measures are comparable, not total system demand. Inspect local/UTC and settlement-period numbering; avoid DST transition month. | D1 | AC1 | T1 plus artefact |
| R2 — Stage forecast and actual files, normalize into unique settlement_date/period keys, record rejected values, duplicates and forecast vintage. Use deterministic rule retaining intended day-ahead issue, not hindsight; if archive lacks issue timestamp document publisher guarantee or block unverifiable claim. | D2 | AC2 | T2 plus artefact |
| R3 — Build explicit calendar spine (48 half-hour periods per day for verified non-DST month) and join both sides; show missing/ineligible values, no zero-filling. Preserve raw forecast and outturn rows and lineage. | D2 | AC2 | T3 plus artefact |
| R4 — Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture. | D3 | AC3 | T4 plus artefact |
| R5 — Document run/recovery and decision; no new forecast model or live grid operation. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
