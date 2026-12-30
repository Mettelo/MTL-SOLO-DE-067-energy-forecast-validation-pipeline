# Requirements traceability — MTL-SOLO-DE-067

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Freeze September 2026 input versions and confirm comparable ND definition and UK clock time. Read official forecast point definitions and actual settlement-period rules. | D1 | AC1 | T1 plus artefact |
| R2 — Stage source files and filter DAYSAHEAD=1, four defined F_Point categories and valid pre-target forecast timestamps; choose latest eligible issue per date/point, isolate conflicting duplicates and unverifiable time records. Actual rows must be indicator A where present; validate period 1–48 and ND. | D2 | AC2 | T2 plus artefact |
| R3 — Aggregate actual ND to matching forecast-point windows: OM min SP1–15; DM max SP16–26; Dm min SP27–33; EM max SP34–48 (half-hour ending, 24:00 belongs to same settlement date). Require complete windows. Build date × four points spine (120), join forecast and outturn on date/point, keep missing/ineligible records visible. | D2 | AC2 | T3 plus artefact |
| R4 — Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay. | D3 | AC3 | T4 plus artefact |
| R5 — Document run/recovery and decision; no new forecast model or live grid operation. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
