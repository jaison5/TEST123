# Nikkei 225 external validation: protocol

Written 2026-12-16 (UTC+8) before any outcome statistic on the Nikkei 225 was computed. It is frozen by recording its SHA-256 and time in `NIKKEI_VALIDATION_PROTOCOL.sha256` and setting the file read-only. It is not changed afterwards; any deviation goes into `validation/PROJECT_STATE.md` as a dated change.

## 1. Why this market, and what was looked at before freezing

- **Untouched.** In this research program no event, position, forecast or return statistic has been computed on the Nikkei 225.
  - The series was downloaded on 2026-12-16 at 10:46 for a confirmation step that was never run (`solve/SOLVE_CHANGES.md`, item 3).
  - The file is unchanged since then: SHA-256 `9325c21131d7624dc6d94bec104a7e8c5be55c5d1544be87ce76d579c83c1757`, as recorded at download.
- **Seen before freezing (feasibility only):** `validation/results/nikkei_precheck.json`, produced by `validation/code/nikkei_precheck.py`. It contains data-quality facts and the number of E1 events, and nothing else:
  - 19,260 usable closes from 1949-05-16 to 2026-12-15;
  - 982 blank FRED rows (holidays), no duplicates, at least 241 trading days in every full year, longest run of zero returns 5 days, largest absolute daily log return 16.1%;
  - 110 E1 events from 1950-01-04, of which 62 are calm-start (24 in 1950–1989, 38 in 1990–2026).
- **Data rules, taken unchanged from `solve/SOLVE_PLAN.md` §7.** That plan was frozen on 2026-12-16 at 10:26:27, before the file was downloaded: closes, blank days dropped, strategy returns plus 1% per year dividends, cash return 0, decision days from 1950-01-04.

## 2. Data and strategy (identical to the paper unless stated)

| Item | Specification |
|---|---|
| Series | FRED `NIKKEI225` daily close (price index); blank rows dropped; no outlier removal |
| Log return for forecasts and events | l_t = ln(C_t / C_{t−1}) |
| Strategy asset return | R_t = exp(l_t) − 1 + 0.01/252 (the 1% dividend convention above) |
| Cash | 0 |
| Forecast | σ̂_t = √(252 × mean of the last 20 squared log returns), as in the paper |
| Rule | VT-20d: w = min(1, 0.20 / σ̂), decided at close t, held from t+2, 5 bp one-way cost |
| Events | E1: a fall of ≥ 10% within 20 trading days; candidates within 5 days merged. Calm-start if σ̂ at the peak ≤ 20% |
| Window | 60 trading days after the peak, truncated at the end of the data (as `regime_sim.eval_series`) |
| Analysed peaks | from 1950-01-04 to 20 trading days before the last observation |
| Timing metric T | The paper's T: compounded return of the strategy minus a constant mix that holds the strategy's own average position over the window |

The code is `paper/regime_sim.py` (functions `vols`, `held`, `find_e1`, `eval_series`, `seg_stats`, `predictive`), unchanged.

## 3. Model predictions (stage A, before any Nikkei outcome is computed)

- **Parameters:** the six existing MS2-t estimates in `paper/regime_results.json` (key `params`), estimated for paper Section 8 under `REGIME_PLAN.md`. They are used as they are: no re-estimation, and no Nikkei data enter the predictions.
- **Simulation:** for each estimate, `regime_sim.predictive` with seed 20261216 + i (i = 0…5, in the order SP-e, SP-l, NDX-l, QQQ, TW-e, TW-l) and 1,000 histories. Each history covers the number of analysed Nikkei days (the only Nikkei input to stage A).
- **Prediction:** the equal-weight mixture of the 6,000 simulated values of each statistic.
  - The mixture represents uncertainty about which historical calibration applies. It is fixed now and not reweighted.
  - Its ranges are wide, so the model test below is a **weak** consistency check, and the results file will say so.
- The ranges of each single calibration are reported as well, but carry no verdict.
- Stage A writes `validation/results/nikkei_stageA.json` and records its SHA-256 before stage B starts.

## 4. Statistics and verdicts (stage B, run once)

Statistics as in paper Section 8 (`seg_stats`), for VT-20d over the analysed period:

| Code | Statistic |
|---|---|
| V1 | median of σ̂ at calm peaks ÷ realized volatility over the next 20 days |
| V2 | median number of days after a calm peak until σ̂ first exceeds 20% |
| V3 | share of calm-start events with T < 0 |
| V4 | mean T in calm-start events (pp) |
| V5 | mean of (position during the fall − position after the trough) |
| V6 | calm-start events per decade |
| V7 | V1 for high-volatility events |

**Family D: the blind spot in an untouched market (no model involved).** Holm across D1–D3 at α = 0.05.

| Test | Hypothesis | Method |
|---|---|---|
| D1 | VT-20d trails its constant mix in more than half of the calm-start crashes | one-sided exact binomial sign test on T < 0 |
| D2 | mean T < 0 in calm-start crashes | one-sided Wilcoxon signed-rank test |
| D3 | the forecast lags more at calm-start peaks than at high-volatility peaks | one-sided Mann–Whitney test, calm ratio < high-volatility ratio |

**Family M: are the model's predictions consistent?**

- Applied to V1, V3 and V4, the verdict statistics of Section 8.
- Mid-rank percentile q of the observed value among the 6,000 mixture values; two-sided p = 2 min(q, 1 − q).
- Holm across the three; a prediction is **consistent** if its Holm-adjusted p ≥ 0.05.
- The results also report whether each value lies inside the central 90% of the mixture.

**Report only, no verdict:**

- V2 (delay), V5 (exposure adjustment), V6, V7;
- the D tests on clusters (calm-start events with peaks within 20 trading days averaged);
- the sub-periods 1950–1989 and 1990–2026;
- full-period figures over the analysed period for VT-20d, buy-and-hold and the constant mix at VT-20d's full-period average position: annualized return, volatility, Sharpe ratio (cash 0), maximum drawdown, 5% expected shortfall of daily returns, and turnover.

**Inadequacy rule:** if fewer than 8 calm-start events are analysed, families D and M are reported as inconclusive. (The pre-check found 62.)

## 5. Wording of conclusions (fixed now)

- **D:**
  - All three rejected: "In the Nikkei 225, a market not used before, VT-20d trails a constant mix with its own average position in calm-start crashes, and its forecast lags more at calm peaks."
  - Some rejected: name those that are rejected and those that are not.
  - None rejected: "The blind spot is not detected in the Nikkei 225."
- **M:**
  - All three consistent: "The model-averaged predictions of the forecast lag, the frequency of trailing and the mean loss are not rejected in the Nikkei 225 (a weak test: the ranges are wide)."
  - Otherwise: name each statistic that is rejected and the direction of the miss.
- Neither family is a test of any remedy. Nothing in this exercise changes the model, its parameters or any threshold used elsewhere in the paper.

## 6. Integrity

- **What the hash shows:** the hash and time are recorded locally. They show that the file has not changed since that time, but they are not a trusted public timestamp. No OSF registration was made before the test.
- **Single run:** stage B runs once. A lock file `validation/results/nikkei_stageB.done` prevents a second run.
- **Errors after stage B:** if a coding error is found after stage B, the original output is kept, and the correction and both results are reported.
