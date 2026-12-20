# Task 04: Present Quantified Recommendations

Simulated retail profitability practice case (fictional data, not a real client).

## Objective
Rank three margin improvements and estimate their impact.

## Files
- `retail-sales-raw-7.csv`: raw input
- `data-dictionary-3.csv`: field definitions
- `analysis.ipynb`: full analysis (run top to bottom)
- `clean-sales-output.csv`: cleaned sales rows (444)
- `ranked-recommendations.csv`: ranked actions and impact
- `validation-template-4.csv`: 3 validation cases with evidence
- `chart-*.png`: charts used in the presentation
- `decision-memo.pdf`, `presentation.pdf`: deliverables

## Setup
Python 3.13, pandas, matplotlib. Put the CSV files in the same folder as the notebook and run all cells.

## Original-to-output workflow
1. 525 raw rows loaded
2. 25 duplicates removed
3. 10 invalid dates removed
4. 7 rows with missing quantity/price/cost removed (483 clean rows)
5. Category and region names standardised (e.g. "office" -> "Office"); 0 new duplicates
6. 39 returned orders excluded (444 sales rows)
7. revenue = quantity x unit_price; cost = quantity x unit_cost; margin = revenue - cost
8. Net sales 699,180; total margin 244,662.88 (34.99%)
9. Three scenarios estimated and ranked

## Results
| Rank | Action | Estimated impact |
|---|---|---|
| 1 | Office price +3% | 5,172.60 |
| 2 | Returns -25% | 5,141.80 |
| 3 | South unit cost -5% | 4,729.53 |

## Assumptions
- Sales volume stays the same after a price increase
- Returned orders saved are kept as sales at their original margin
- The cost reduction is fully achieved
- Impacts overlap slightly, so the total is approximate

## Validation
Three cases in `validation-template-4.csv`: normal input, missing input, constraint violation. All PASS.

## Limitations
Synthetic data, scenario estimates not forecasts. No discount or time fields. Ranks 1 and 2 differ by only 31.