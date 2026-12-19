# Demand Forecasting (simulated): Tasks 01, 02, 03 and 04

Simulated demand forecasting exercise. **All data is synthetic** (supplied `practice-data.csv`). No credentials, personal data or external systems are used. The one extra input, a what-if promotion calendar in Task 04, is invented and labeled synthetic.

## Contents
- [Repository layout](#repository-layout)
- [Task 01: Prepare time series](#task-01-prepare-time-series)
- [Task 02: Chronological baseline](#task-02-chronological-baseline)
- [Task 03: Compare forecast errors](#task-03-compare-forecast-errors)
- [Task 04: Reproducible forecast package](#task-04-reproducible-forecast-package)

## Repository layout
| Folder | Task | Main deliverable |
|--------|------|------------------|
| `task01/` | Prepare time series | `output/clean_series.csv` |
| `task02/` | Chronological baseline | `baseline_notebook.ipynb` |
| `task03/` | Compare forecast errors | `output/error-comparison.csv` |
| `task04/` (the `forecast_package/` folder) | Package reproducible forecast | `outputs/forecast.csv` |

All four tasks use the same synthetic `practice-data.csv`. Task 01 cleans and checks it, Task 02 compares two baselines on a chronological holdout, Task 03 compares forecast errors per SKU and by promotion, and Task 04 packages a reproducible forecast with a saved configuration, a backtest against baselines, and validation evidence.

---

# Task 01: Prepare time series

Run all commands from inside `task01/`.

## Setup and run
Python 3.10+.
```
pip install -r requirements.txt
python prepare_series.py            # input/ -> clean_series.csv, gap_report.csv
python analyze.py                   # summary_by_sku.csv, demand_by_sku.png
python tests/run_validation.py      # validation-results.csv; exit code 0 = all pass
```

## Files
| Path | Contents |
|------|----------|
| `input/` | Original supplied files, unmodified |
| `output/clean_series.csv` | Main deliverable: 160 rows sorted by SKU, then date |
| `output/gap_report.csv` | Missing SKU-dates and gap type |
| `output/summary_by_sku.csv` | Descriptive statistics and promotion comparison |
| `output/demand_by_sku.png` | Daily demand with promotion days marked |
| `output/validation-results.csv` | Completed validation cases, in the template's columns |
| `output/test-log.txt` | Console log of the validation run |

## Input assumptions
| Field | Rule |
|-------|------|
| `date` | `YYYY-MM-DD`, daily frequency |
| `sku` | Non-blank text identifier |
| `units` | Non-negative whole number |
| `promotion` | 0 = no promotion, 1 = promotion |
| key | One row per (`sku`, `date`) |

The dictionary does not spell out types or ranges; these rules are inferred from it and from the data.

## Workflow
1. Read every field as text, so blanks are not converted silently.
2. Check all rules above. Any violation rejects the file and reports the line numbers.
3. Sort by `sku`, then `date`.
4. Detect internal gaps by comparing each date with the previous date for that SKU.
5. Detect trailing gaps by comparing each SKU's last date with the latest date received in the file.
6. Export. The only change to the data is row order. Nothing is filled, interpolated or dropped.

## Findings
- 160 rows, 3 SKUs, 1 Jan to 23 Feb 2026. No duplicates, blanks or invalid values.
- No internal gaps. Two trailing gaps: SKU-02 and SKU-03 have no row for 23 Feb.

| SKU | Days | Mean units | Mean, promo | Mean, no promo | Difference |
|-----|------|------------|-------------|----------------|------------|
| SKU-01 | 54 | 28.83 | 31.50 | 26.36 | +19.5% |
| SKU-02 | 53 | 28.53 | 31.24 | 26.11 | +19.7% |
| SKU-03 | 53 | 27.77 | 30.48 | 25.70 | +18.6% |

- Demand trends upward. Across all SKUs, mean daily units rose from 23.69 (1-14 Jan) to 33.19 (9-22 Feb), about +40%.
- Promotion days were also more frequent in the later window (45% vs 36% of rows), so trend and promotion effects are partly mixed.

## Validation
7 of 7 cases pass: normal input, empty file, blank value, negative units, duplicate key, injected internal gap, and a no-future-values check (output for January is identical whether or not February data exists).

## Limitations
- The 23 Feb gaps could be late-arriving data rather than missing sales; the file cannot tell us which.
- If every SKU lacks the same trailing date, that gap is undetectable without an external calendar.
- 54 days is too short to assess monthly or yearly seasonality.
- Promotion differences are raw averages, not causal estimates.
- Summary statistics use the full history. Recompute them on the training window only before using them as model features.

---

# Task 02: Chronological baseline

Compare a last-value and a moving-average baseline on a chronological holdout. Run all commands from inside `task02/`.

## Files
| Path | Purpose |
|------|---------|
| `baseline_notebook.ipynb` | Deliverable: executed notebook in EDA-style cells (data checks, EDA charts, split, both baselines, comparison, validation) |
| `input/practice-data.csv`, `input/data-dictionary.csv`, `input/validation-template.csv` | Original inputs, unmodified copies |
| `output/baseline_metrics.csv` | MAE / RMSE / sMAPE / bias per SKU and model |
| `output/baseline_forecasts.csv` | Holdout actual vs forecast, row by row |
| `output/baseline_comparison.png` | Plot of train, holdout and both forecasts per SKU |
| `output/validation-results.csv` (= `validation-template-completed.csv`) | Filled validation template, T01-T03 |
| `requirements.txt` | Python packages needed to re-run the notebook |
| `video/Task02_Baseline_Explained.mp4` | Optional narrated walkthrough (about 5.5 min) |

Workflow: `input/practice-data.csv` -> `load_and_validate` (no changes to values; only sorted) -> per-SKU chronological split -> forecasts -> `output/`.

## Tools
Python 3, pandas, numpy, matplotlib, seaborn, Jupyter (nbconvert). Run locally; no external services, credentials or personal data.

## Steps
1. Load `input/practice-data.csv` and validate it (no imputation).
2. Split each SKU chronologically: last 14 days = holdout.
3. Build the last-value and moving-average baselines (k chosen on training data only).
4. Compare on the holdout; save metrics, forecasts and plot to `output/`.
5. Run validation cases T01-T03 and record expected vs observed vs evidence.

## Method
* Per-SKU daily series; **holdout = last 14 days**, training = everything before (no shuffling; leakage assert).
* **Last-value**: repeat the last training value for 14 days.
* **Moving average**: repeat the mean of the last *k* training days; *k* in {3, 7, 14} chosen on training data only (rolling one-step error), never on the holdout.
* `promotion` is not used by the baselines.

## Result (pooled over 42 holdout rows per model)
| Model | MAE | RMSE | sMAPE % | bias |
|-------|-----|------|---------|------|
| last_value | 5.52 | 6.54 | 17.75 | 4.14 |
| moving_average (k=14) | 4.41 | 5.29 | 13.62 | 3.38 |

Per SKU, last-value is marginally better on SKU-01 (MAE 4.14 vs 4.39) and SKU-02 (4.07 vs 4.11); the moving average is much better on SKU-03 (4.73 vs 8.36), which drives the overall result. Both under-forecast because demand trends upward.

## Validation (see `output/validation-results.csv`)
T01 normal input (hand-checkable tiny series + real data), T02 empty / missing-value input, T03 constraint violations (negative units, series shorter than horizon, window longer than history). All three: PASS, with expected vs observed text recorded by the notebook itself.

## Assumptions and decisions
See the table at the top of the notebook (A1-A7). Missing values are rejected, not imputed.

## Limitations
Short series (53-54 points), single 14-day split, flat multi-step forecasts cannot follow the trend, k grid ends at 14, `promotion` ignored (promo days average about 31 vs 26 units), no seasonality check, synthetic data.

## Reproduce
```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace baseline_notebook.ipynb
```
The notebook has no randomness.

---

# Task 03: Compare forecast errors

Calculates MAE and RMSE for each SKU and inspects errors on promotion vs non-promotion days. Run all commands from inside `task03/`.

## Original-to-output workflow

```
input/practice-data.csv  (original, unmodified: date, sku, units, promotion; 160 rows)
        |  forecast_errors.py  (baseline forecasts built from the input only)
        v
output/forecasts.csv            row-level actual, forecast, error
output/error-comparison.csv     MAE, RMSE, bias per SKU x model   <-- main deliverable
output/error-by-promotion.csv   same metrics split by promotion = 0 / 1
        |  run_validation.py
        v
validation-results.csv          validation cases (template columns filled in)
```

## Tools

Python 3, pandas, numpy, matplotlib, seaborn, Jupyter/Google Colab. Files:

| File | Purpose |
|---|---|
| `input/practice-data.csv` | Original synthetic input (unmodified); `data-dictionary.csv` and `validation-template.csv` are the supplied helpers |
| `Demand_Forecast_Error_Analysis.ipynb` | Executed notebook: code, outputs and charts (naive baseline only) |
| `forecast_errors.py` | Script version; produces both baselines (naive and 7-day average) |
| `output/error-comparison.csv` | **Error comparison**: MAE, RMSE, bias per SKU and model |
| `output/error-by-promotion.csv` | Promotion vs non-promotion errors |
| `validation-results.csv` | Validation cases: expected, observed, pass/fail, evidence |
| `run_validation.py` | Runs the validation cases |

## How to reproduce

Requires Python 3.9+ (standard library only; `pandas`/`numpy` only for validation case T04).

```
python3 forecast_errors.py input/practice-data.csv output
python3 run_validation.py
```

For the notebook, upload `practice-data.csv` to Colab (or keep it in `input/`) and run all cells.

## Method and decisions

- **No forecast column was supplied**, and the preceding task output was not available. Following the learning guide, two small baselines were reconstructed from the input:
  - `naive_lag1`: forecast = previous day's units (same SKU).
  - `ma7`: forecast = mean of the previous 7 days' units (same SKU).
- Days without enough history (first day for naive, first 7 days for ma7) get no forecast and are excluded, not filled in. This is why n differs by model (naive 52-53, ma7 46-47).
- MAE = mean(|actual - forecast|); RMSE = sqrt(mean((actual - forecast)^2)). Bias = mean(actual - forecast); positive means under-forecasting.
- The final row (2026-02-23) exists only for SKU-01, so SKU-01 has one more observation than the others. Nothing was imputed.
- Validation rules: `units >= 0`, `promotion` in {0, 1}, no blank required fields. Invalid input stops the run with an error.

## Results

| SKU | Model | n | MAE | RMSE |
|---|---|---|---|---|
| SKU-01 | ma7 | 47 | 3.80 | 4.73 |
| SKU-01 | naive_lag1 | 53 | 4.74 | 5.97 |
| SKU-02 | ma7 | 46 | 3.41 | 4.25 |
| SKU-02 | naive_lag1 | 52 | 5.35 | 6.34 |
| SKU-03 | ma7 | 46 | 4.07 | 4.79 |
| SKU-03 | naive_lag1 | 52 | 5.13 | 6.34 |

**Findings**

- `ma7` beats `naive_lag1` on both MAE and RMSE for every SKU. Averaging smooths day-to-day noise that the naive forecast passes straight through.
- **Promotion errors:** for both models and all SKUs, MAE is higher on promotion days than non-promotion days (e.g. SKU-02 ma7: 4.11 vs 2.83). The bias flips sign: promotion days are under-forecast (bias about +3.4 to +4.2 units) and non-promotion days are over-forecast (about -1.5 to -3.3). Neither baseline knows about promotions, so they miss the promotion lift. A forecast that uses the promotion flag is the obvious next step.
- RMSE is above MAE everywhere, which indicates some larger misses; the largest ones tend to fall on promotion days.

## Validation

See `validation-results.csv` (5 cases, all PASS, each with expected, observed and evidence):
T01 normal input (hand-calculated), T02 empty/missing input, T03 constraint violations, T04 independent pandas cross-check on the full data, T05 input integrity.

## Limitations

- Baselines are in-sample reconstructions, not trained models, and are only meant to demonstrate the error comparison.
- Series are short (about 53 days per SKU), so differences between models and the promotion split rest on small samples (about 21-30 rows per group).
- Upward trend in the data is not modelled; this contributes to the positive overall bias.
- Day-of-week effects were not examined.
- The date column is treated as daily. No internal gaps were detected; the only gaps are the two trailing ones for SKU-02 and SKU-03 on 2026-02-23 (see Task 01), and the script does not enforce a gap-free calendar.

---

# Task 04: Reproducible forecast package

Packages a reproducible demand forecast: a saved model configuration, a forecast rerun from fixed inputs, a rolling backtest against baselines, and validation evidence. Run all commands from the package root (the `forecast_package/` folder, referred to as `task04/` in the repository layout).

## Part A. Task requirements (done first)

| Requirement from the task brief | Where it is met |
|---|---|
| Save model configuration | `config/model_config.json` holds every model setting (features, alpha, horizon, backtest, interval, rounding) |
| Rerun forecast from fixed inputs | `python src/forecast.py --config config/model_config.json --input data/practice-data.working.csv --outdir outputs`; a rerun gives byte-identical `forecast.csv` and `metrics.json` (test T04), with SHA-256 hashes in `outputs/run_manifest.json` |
| Use `practice-data.csv` as input; label any extra synthetic input | Input copied unchanged to `data/practice-data.original.csv` (read-only) and `...working.csv`; the only extra file is labeled synthetic (`data/SYNTHETIC_README.txt`) |
| Required output: reproducible forecast package | This folder / `forecast_package.zip`; main output `outputs/forecast.csv` |
| Validation evidence, at least 3 cases with expected / observed / evidence | `evidence/validation-results.csv` (same columns as `validation-template.csv`), 10 cases, plus `evidence/validation-log.txt` |
| Normal, empty/missing-input and constraint-violation cases (learning guide step 4) | T01 normal, T02 empty/missing, T03 and T10 constraint violations |
| Do not silently replace missing values | T05: 2 missing rows are reported, not imputed |
| Short README with tools, steps, assumptions, limitations; original-to-output workflow | This section |
| Keep field names/units documented | `data/data-dictionary.csv` (date, sku, units, promotion) |

### Package contents
| Path | Purpose |
|---|---|
| `SUBMISSION_CHECKLIST.md` | Task checklist, ticked only where `tests/verify_checklist.py` confirmed it |
| `config/model_config.json` | Saved model configuration |
| `data/` | Original input (read-only), working copy, data dictionary, labeled synthetic promotion calendar |
| `src/forecast.py`, `src/plot.py` | Forecast pipeline and charts |
| `outputs/` | `forecast.csv` (main output), backtest files, `metrics.json`, `run_manifest.json` |
| `tests/run_validation.py`, `tests/verify_checklist.py` | Validation cases; checklist verifier |
| `evidence/` | Validation results and log, checklist verification, charts |
| `notebooks/Demand_Forecast_Analysis.ipynb` | Data analysis with saved outputs (needs `practice-data.csv`; reads `data/` when run from `notebooks/`) |

### Setup and rerun
Python 3.12 (tested with numpy 2.5.4, pandas 3.0.6; `pip install -r requirements.txt`). From the package root:
```
python src/forecast.py --config config/model_config.json --input data/practice-data.working.csv --outdir outputs
python tests/run_validation.py      # rewrites evidence/validation-results.csv; exit code 0 if all pass
python src/plot.py                  # optional charts
```
Expected `forecast.csv` SHA-256: `54acfebc875da102a2c1300f6a007081826411dc82172faddc9952378bddcaa7`.

### Original-to-output workflow
`practice-data.original.csv` -> copy to `practice-data.working.csv` (no edits needed) -> validate (schema, nulls, units >= 0, promotion in {0,1}, no duplicate date+sku, gap report) -> rolling-origin backtest -> final per-SKU ridge fit on all data -> 14-day forecast in two scenarios with intervals -> `forecast.csv`, `backtest_detail.csv`, `backtest_comparison.csv`, `metrics.json`, `run_manifest.json`.

### Data findings
- 160 rows, 4 fields, 3 SKUs, 2026-01-01 to 2026-02-23; no nulls or duplicates.
- **2 gaps:** 2026-02-23 exists only for SKU-01 (3 x 54 = 162 expected). Reported, not imputed.
- Promotion days average about 31.1 units vs 26.0 without (about +19%), and demand rises over time (about 25.7 mean units in January vs 32.1 in February) with similar promotion share in both months, so both promotion and trend are modeled.

## Part B. Improvements added on top
1. **Rolling-origin backtest against baselines** (replaces a single 7-day holdout): 4 expanding-window folds x 7 days per SKU, 82 scored points. Models compared: the ridge model, last observed value, training mean, and promotion-aware training mean.
2. **80% prediction intervals** (`lower`, `upper` in `forecast.csv`) from pooled ridge backtest residual quantiles.
3. **Two forecast scenarios:** `baseline_no_promo` (no promotion; the config assumption) and `synthetic_promo_calendar` (what-if with promotion every other day, invented and labeled synthetic).
4. **Stronger validation:** 10 cases instead of 7, adding model-vs-baseline (T08), scenario behavior (T09) and calendar-coverage constraint (T10). Config checks are also enforced by the script.
5. **Charts:** `evidence/forecast_plot.png`, `evidence/backtest_comparison.png`.

### Results (rolling backtest, 82 points)
| Model | MAE | RMSE | Bias |
|---|---|---|---|
| **Ridge (trend + promotion + weekday)** | **3.20** | **3.98** | +0.49 |
| Last observed value | 4.29 | 5.23 | +2.39 |
| Training mean | 5.62 | 6.79 | +5.28 |
| Promotion-aware training mean | 5.31 | 6.32 | +5.21 |

By SKU, ridge MAE is 3.04 (SKU-01), 2.93 (SKU-02) and 3.63 (SKU-03). By promotion flag it is 3.09 (no promo) and 3.31 (promo). The mean-based baselines are biased low because they ignore the upward trend; the promotion-aware version barely helps for the same reason. In the promo scenario, forecasts are 3 to 5 units higher than baseline on promo days (mean +4.2), consistent with the observed lift of about 5 units.

### Decisions
| Decision | Reason |
|---|---|
| Per-SKU ridge regression (trend, promotion, weekday), alpha 1.0 | Small data (about 53 rows per SKU); simple, deterministic, inspectable, closed-form with no randomness |
| Only numpy/pandas | Minimal dependencies for easier reproduction |
| Default future promotion = 0, plus a synthetic what-if calendar | No promotion calendar was supplied; both are shown rather than guessing |
| Problems are reported or rejected, never silently fixed | Learning guide: do not silently replace missing values |
| Common forecast start (2026-02-24) for all SKUs | Consistent horizons despite SKU-02/03 lacking 02-23 |
| Integer, non-negative forecasts | Units are whole counts |

## Limitations
- About 8 weeks of data: weekday effects are weak and noisy (daily means range only 26.8 to 29.3), and no yearly seasonality can be learned.
- The linear trend (about +0.2 units/day for SKU-01) is extrapolated for 14 days and may overshoot if growth flattens.
- Intervals come from the same backtest residuals (only 82 points), so they are approximate; in-sample coverage is 78% for a nominal 80%, and real coverage may be lower. Interval width is the same for every SKU and day.
- The synthetic promotion calendar is invented; scenario forecasts show what the model implies, not a business plan.
- Baselines use a flat multi-step forecast. A one-step "previous day" forecast that sees yesterday's actual value is an easier task and not directly comparable.
- Reproducibility is guaranteed for the recorded library versions; other versions may differ in floating-point rounding. T07 compares against the uploaded file only when that path exists.
- The preceding task's output was not supplied, so the baseline was built from the practice input, as the guide allows.

## Submission checklist status
See `SUBMISSION_CHECKLIST.md`. Run `python tests/verify_checklist.py` to re-verify (it also regenerates the file). A repository or shared link, if you submit one, must be checked by you.
