# Demand Forecasting (simulated): Tasks 01, 02 and 03

Simulated demand forecasting exercise. **All data is synthetic** (supplied `practice-data.csv`). No credentials, personal data or external systems are used.

## Contents
- [Repository layout](#repository-layout)
- [Task 01: Prepare time series](#task-01-prepare-time-series)
- [Task 02: Chronological baseline](#task-02-chronological-baseline)
- [Task 03: Compare forecast errors](#task-03-compare-forecast-errors)

## Repository layout
| Folder | Task | Main deliverable |
|--------|------|------------------|
| `task01/` | Prepare time series | `output/clean_series.csv` |
| `task02/` | Chronological baseline | `baseline_notebook.ipynb` |
| `task03/` | Compare forecast errors | `output/error-comparison.csv` |

All three tasks use the same synthetic `practice-data.csv`. Task 01 cleans and checks it, Task 02 compares two baselines on a chronological holdout, and Task 03 compares forecast errors per SKU and by promotion.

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
- The date column is treated as daily with no gaps; gaps were not detected, but the script does not enforce this.
