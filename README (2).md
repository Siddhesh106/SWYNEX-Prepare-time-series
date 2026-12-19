# Demand Forecasting (simulated): Task 01 and Task 02

Simulated demand forecasting exercise. **All data is synthetic** (supplied `practice-data.csv`). No credentials, personal data or external systems are used.

## Contents
- [Repository layout](#repository-layout)
- [Task 01: Prepare time series](#task-01-prepare-time-series)
- [Task 02: Chronological baseline](#task-02-chronological-baseline)

## Repository layout
| Folder | Task | Main deliverable |
|--------|------|------------------|
| `task01/` | Prepare time series | `output/clean_series.csv` |
| `task02/` | Chronological baseline | `baseline_notebook.ipynb` |

Task 02 builds on the same `practice-data.csv` that Task 01 cleans and checks.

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
