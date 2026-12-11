# Director Tenure and Board Refreshment

## Question
Do long-serving directors help or hurt the firm? We examine whether boards with longer average tenure act as better advisors due to experience or as weaker monitors due to closeness to management. Specifically, we study the relationship between director tenure, board turnover/refreshment, earnings quality, and future stock returns.

## Data
US firm-year data from:
- ISS Directors (board composition, tenure, committee membership)
- Compustat (financial statements for accruals and firm controls)
- CRSP (stock returns)

Data were accessed via WRDS. Only analysis code and outputs are shared; raw licensed data are not included.

## Methods
- Constructed board-level measures: mean/median tenure, percentage of directors with ≥15 years tenure, audit committee tenure, incoming/departure rates, and total turnover.
- Estimated discretionary accruals using the Modified Jones model (industry-year regressions of total accruals on inverse lagged assets, change in revenue minus change in receivables, and scaled PPE). Absolute discretionary accruals proxy for lower earnings quality.
- Linked board data to financials via CUSIP.
- Winsorized continuous variables at 1%/99%.
- Ran OLS regressions of |DACC| and |total accruals| on tenure measures, controlling for board turnover, board size, firm size, ROA, leverage, loss status, and fiscal-year fixed effects.

Sample: ~19,500 firm-years across 17 fiscal years after filters.

## Main Findings

Across ~19,550 US firm-years (2007–2024) from ISS Directors, Compustat, and CRSP:

Earnings quality

Longer director tenure is associated with better earnings quality (lower absolute discretionary and total accruals), not worse. A one-year increase in mean board tenure is linked to a 0.00055 decline in |DACC| (p < 0.001). The share of directors with ≥15 years of service shows the same pattern. Board turnover, by contrast, is positively associated with higher absolute accruals.A quadratic specification indicates a U-shaped relationship: accruals fall as tenure rises up to roughly 10.6 years, then edge up slightly at very long tenures. Most boards in the sample sit below this turning point, so the overall association remains negative. Results hold after industry fixed effects and other robustness checks. These findings favour the experience view over the weaker-monitor (entrenchment) hypothesis.

Future stock returns

Longer-tenured boards are associated with modestly higher subsequent 12-month returns. Firms in the highest tenure quintile (average ~14.6 years) earned a mean return of 16.3%, versus 14.3% for the lowest quintile (average ~4.2 years). In a regression controlling for turnover, size, profitability, leverage, and year fixed effects, one extra year of average tenure is linked to about 0.21 percentage points higher next-year return (p ≈ 0.003). Turnover itself is not significant.

Overall

The evidence aligns more closely with an experience and advising role for longer-serving directors than with broad concerns about entrenchment. Steady board experience paired with moderate refreshment appears more constructive than frequent turnover. All results are associations, not causal effects.
