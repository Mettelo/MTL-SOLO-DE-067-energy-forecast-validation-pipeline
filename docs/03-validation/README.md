# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Calculate forecast minus actual extrema, absolute error, MAE and bias (MW) for valid matched points. Output date and point summaries and quality ledger; reconcile counts and test forecast duplicate, incomplete window and replay.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time/definition | Inspect source metadata, five date/point keys and constituent actual windows. | Same ND definition, local clock and matching extrema; unverifiable mapping blocked. |
| T2 — Completeness | Reconcile 120 calendar combinations and all expected actual periods within each window. | All expected points accounted for; incomplete windows unscored; no duplicate facts. |
| T3 — Vintage/fixture | Inject labelled duplicate, invalid period and incomplete-window fixture; audit selected issue timestamp. | Explicit reject/deterministic selection; no hindsight leakage. |
| T4 — Error check | Independently calculate five actual window extrema, errors and MAE/bias. | Agreement at declared precision. |
| T5 — Rerun | Re-run from same raw bytes. | Identical matched keys and metrics; no uncontrolled duplicate. |
