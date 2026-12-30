# Measurable success outcomes — MTL-SOLO-DE-067

Can an auditable local pipeline reconcile four daily day-ahead demand-forecast points with their corresponding actual demand extrema, with transparent exceptions?

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched point coverage | Valid matched date/point keys / 120 expected keys; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final date/point keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

Report actual values, exact denominator and unit, calculation query/script, release and filter, exceptions and comparisons. Missing metric is unavailable, not zero. Proposed targets are not results; if model misses target explain retain/rework decision. Independent manual/source spot checks required.

**Worked illustration:** Illustrative: evening peak forecast 31,000 MW; actual maximum ND in SP34–48 is 30,500 MW. Error +500 MW; absolute error 500 MW.

Record all results in final submission; no unsupported generalisation. No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.
