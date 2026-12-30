# Business case study — Electricity Demand Forecast Validation Pipeline

## Client and situation
Energy data operations analyst is the simulated commissioner, not a real engagement or endorsement. Historic forecast and outturn files are separate, so analysts cannot reliably see day-ahead forecast errors without consistent time alignment and data quality checks.

## Objective and decision
Can an auditable local pipeline reconcile four daily day-ahead demand-forecast points with their corresponding actual demand extrema, with transparent exceptions?

## Scope and assumptions
September 2026, a fully published non-clock-change month, 30 dates × four forecast points (120 expected combinations); national demand (ND), not TSD; choose latest valid day-ahead forecast issue before target local day per date/point. Data represent their documented release and coverage; verify actual schema and values. Timebox 10–14 days, one participant, no paid service.

## Questions
1. How many of the 120 expected date/forecast-point combinations have a valid day-ahead forecast and complete matching actual window?
2. How large are mean absolute error and signed bias, and which days are greatest?
3. Can rerunning the pipeline reproduce the exact matched date/forecast-point combinations without duplicates?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched point coverage | Valid matched date/point keys / 120 expected keys; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final date/point keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

## Limitations
No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
