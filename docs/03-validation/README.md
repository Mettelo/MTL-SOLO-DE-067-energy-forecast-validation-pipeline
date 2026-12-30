# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Calculate signed error forecast minus actual, absolute error, MAE and bias in MW for matched rows; output daily summary and quality ledger. Reconcile counts independently and test replay/duplicate fixture.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time/definition | Inspect metadata and five interval keys against source. | Same ND definition, time basis and horizon; unverifiable mapping blocked. |
| T2 — Completeness | Reconcile expected calendar to both files, matched/unmatched. | Every expected interval accounted for; no duplicate facts. |
| T3 — Vintage/fixture | Inject labelled duplicate and invalid period fixture; audit chosen vintage. | Explicit reject/deterministic selection; no hindsight leakage. |
| T4 — Error check | Calculate five errors and MAE/bias independently. | Agreement at declared precision. |
| T5 — Rerun | Re-run from same raw bytes. | Identical matched keys and metrics; no uncontrolled duplicate. |
