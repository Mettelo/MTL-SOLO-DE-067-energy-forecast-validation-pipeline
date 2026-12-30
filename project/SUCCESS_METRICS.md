# Measurable success outcomes — MTL-SOLO-DE-067

Can an auditable local pipeline supply reconciled half-hour forecasts/outturns with transparent exceptions?

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Matched interval coverage | Valid matched unique intervals / expected calendar intervals; all missing accounted for; proposed ≥95% if sources support. |
| K2 | Duplicate count | Duplicate final interval keys; must be 0. |
| K3 | Mean absolute error | Sum abs(forecast−actual)/matched count MW; independent verification. |
| K4 | Mean bias | Sum(forecast−actual)/matched count MW; signed and exact at chosen precision. |

Report actual values, exact denominator and unit, calculation query/script, release and filter, exceptions and comparisons. Missing metric is unavailable, not zero. Proposed targets are not results; if model misses target explain retain/rework decision. Independent manual/source spot checks required.

**Worked illustration:** Illustrative: forecast 31,000 MW, actual 30,500 MW; error +500 MW and absolute error 500 MW.

Record all results in final submission; no unsupported generalisation. No operational balancing, forecasting model, market trading or energy procurement recommendations; historical outturn revisions may change later.
