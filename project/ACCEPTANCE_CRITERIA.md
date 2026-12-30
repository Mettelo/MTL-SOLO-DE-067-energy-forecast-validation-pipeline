# Acceptance criteria — MTL-SOLO-DE-067

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time/definition | Inspect source metadata, five date/point keys and constituent actual windows. | Same ND definition, local clock and matching extrema; unverifiable mapping blocked. |
| T2 — Completeness | Reconcile 120 calendar combinations and all expected actual periods within each window. | All expected points accounted for; incomplete windows unscored; no duplicate facts. |
| T3 — Vintage/fixture | Inject labelled duplicate, invalid period and incomplete-window fixture; audit selected issue timestamp. | Explicit reject/deterministic selection; no hindsight leakage. |
| T4 — Error check | Independently calculate five actual window extrema, errors and MAE/bias. | Agreement at declared precision. |
| T5 — Rerun | Re-run from same raw bytes. | Identical matched keys and metrics; no uncontrolled duplicate. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
