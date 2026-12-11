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
(Insert key coefficient results, significance, and interpretation here once the full report is knitted. The analysis tests the weaker-monitor hypothesis against the experience view.)

## Repository Contents
- `index.html`: Knitted report (rename your .html output to this for GitHub Pages).
- Analysis code (upload your .Rmd or .R scripts).
- This README.

## How to View
After enabling GitHub Pages (Settings → Pages → Deploy from branch → main / root), the live report is available at `https://<your-username>.github.io/<this-repo-name>/`.

Do not commit licensed WRDS/Compustat/CRSP data files.
