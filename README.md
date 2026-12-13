# About me
Year 5 student, majoring in accounting. I like playing video games. I am actually interested in coding, but it is a big challenge for me, not as easy as I think. I still do not know what to do in my future, still a little bit confuse, but thank you for being so nice and understanding to all of us. Also thank you for trying the best to held the guest lectures for us. 

# Director Tenure and Board Refreshment
An empirical analysis of how board director tenure and board turnover relate to earnings quality (accrual magnitude) and subsequent stock performance across U.S. non-financial firms.

## Research Questions
1. **Accrual Magnitude (H1):** Are average board tenure and director departure rates associated with the size of a firm's absolute total accruals?
2. **Stock Returns (H2):** Are board tenure and director departures associated with future 3-, 6-, and 12-month raw and market-adjusted stock returns (measured after a 1-month lag)?
3. **Refreshment Interaction (H3):** Does director turnover intensity change the relationship between board tenure and either absolute accruals or 12-month market-adjusted excess returns?

## Data Source
The analysis uses firm-year and monthly return data accessed through WRDS covering fiscal years 2007–2024 (with 2006 accounting figures used for lagged accrual changes):
- **ISS Directors:** Annual director-level governance records, including meeting dates, director names, appointment years, and ages.
- **Compustat:** Annual financial statement data used to construct total accruals, firm size, leverage, and return on assets (ROA).
- **CRSP & CRSP/Compustat Merged (CCM):** Monthly stock returns, delisting returns, value-weighted market returns, and primary/verified security links (`LC`/`LU` and `P`/`C`).

## Methods
- **Name Standardization:** Director names across consecutive annual meetings (300–430 days apart) are standardized to first initial, surname, and appointment year to avoid misclassifying formatting differences as director departures.
- **Data Linking & Cleaning:** Boards are matched to Compustat firms via CUSIP and linked to CRSP securities via two-way unique CCM links. Outcomes are winsorized at the 1st and 99th percentiles.
- **Variables:** Accrual magnitude is measured as absolute balance-sheet total accruals scaled by average total assets (in %). Forward stock performance is measured as compounded 3-, 6-, and 12-month raw returns and market-adjusted excess returns.
- **Regression Models:** OLS regressions include log total assets, leverage, ROA, board size, and formation-year fixed effects, with standard errors clustered by firm (`gvkey`), alongside joint Wald $F$-tests and sensitivity checks (uncapped outcomes, entry rates, quadratic tenure, cash-flow accrual proxy, and fixed-sample/delisting checks).

## Main Findings
- **Earnings Quality (H1):** Overall evidence is weak. Across 12,500 firm-years (1,495 firms), each additional year of average tenure is associated with a 0.024 percentage-point smaller absolute accrual gap ($p = 0.094$), and the joint test of tenure and departures is not statistically significant (p = 0.1113).
- **Stock Returns (H2):** Across 14,115 firm-years (1,624 firms), a 10-percentage-point increase in director departures is associated with 0.914 percentage-point higher 12-month raw returns and 0.713 percentage-point higher 12-month market-adjusted excess returns (95% CI: 0.065 to 1.360; joint $p = 0.0365$). Results at 3- and 6-month horizons are not statistically significant.
- **Interaction Effects (H3):** Higher turnover strengthens the negative association between tenure and the accrual gap (interaction = $-0.017$ percentage points, $p = 0.043$), whereas no significant interaction is observed for 12-month excess returns (p = 0.660).
