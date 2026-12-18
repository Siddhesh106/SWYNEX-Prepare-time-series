# Task 01: Prepare time series

Simulated demand forecasting exercise. All data is synthetic.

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
|---|---|
| `input/` | Original supplied files, unmodified |
| `output/clean_series.csv` | **Main deliverable**: 160 rows sorted by SKU, then date |
| `output/gap_report.csv` | Missing SKU-dates and gap type |
| `output/summary_by_sku.csv` | Descriptive statistics and promotion comparison |
| `output/demand_by_sku.png` | Daily demand with promotion days marked |
| `output/validation-results.csv` | Completed validation cases, in the template's columns |
| `output/test-log.txt` | Console log of the validation run |

## Input assumptions
| Field | Rule |
|---|---|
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
4. Detect **internal** gaps by comparing each date with the previous date for that SKU.
5. Detect **trailing** gaps by comparing each SKU's last date with the latest date received in the file.
6. Export. The only change to the data is row order. Nothing is filled, interpolated or dropped.

## Findings
- 160 rows, 3 SKUs, 1 Jan to 23 Feb 2026. No duplicates, blanks or invalid values.
- No internal gaps. Two trailing gaps: SKU-02 and SKU-03 have no row for 23 Feb.

| SKU | Days | Mean units | Mean, promo | Mean, no promo | Difference |
|---|---:|---:|---:|---:|---:|
| SKU-01 | 54 | 28.83 | 31.50 | 26.36 | +19.5% |
| SKU-02 | 53 | 28.53 | 31.24 | 26.11 | +19.7% |
| SKU-03 | 53 | 27.77 | 30.48 | 25.70 | +18.6% |

- Demand trends upward. Across all SKUs, mean daily units rose from 23.69 (1-14 Jan) to 33.19 (9-22 Feb), about +40%.
- Promotion days were also more frequent in the later window (45% vs 36% of rows), so trend and promotion effects are partly mixed.

## Validation
7 of 7 cases pass: normal input, empty file, blank value, negative units, duplicate key, injected internal gap,
and a no-future-values check (output for January is identical whether or not February data exists).

## Limitations
- The 23 Feb gaps could be late-arriving data rather than missing sales; the file cannot tell us which.
- If every SKU lacks the same trailing date, that gap is undetectable without an external calendar.
- 54 days is too short to assess monthly or yearly seasonality.
- Promotion differences are raw averages, not causal estimates.
- Summary statistics use the full history. Recompute them on the training window only before using them as model features.
