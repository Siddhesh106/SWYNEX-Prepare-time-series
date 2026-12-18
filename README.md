# Task 02 - Chronological Baseline (Demand Forecasting, simulated)

All data is **synthetic** (supplied `practice-data.csv`). No credentials, personal data or external systems are used.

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
Run from this folder. The notebook has no randomness.
