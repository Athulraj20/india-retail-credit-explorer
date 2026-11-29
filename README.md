# India Retail Credit Explorer

A Power BI portfolio project exploring outstanding retail credit across Indian states and credit-card activity across bank issuers. The report uses public Reserve Bank of India data.

![India Retail Credit overview design](previews/overview.png)

## Report pages

| Page | What it covers |
| --- | --- |
| Overview | Outstanding retail credit, year-over-year growth and cards outstanding |
| State Lending | Quarterly credit trends, state and loan-category comparisons, growth drivers and average outstanding balance per account |
| Card Issuers | Issuer rankings, market concentration, share shifts and net changes in cards outstanding |

[State Lending design preview](previews/state-lending.png) · [Card Issuers design preview](previews/card-issuers.png)

The previews show the page designs. Chart marks in the analysis-page previews are illustrative. Open the PBIX for the data-driven visuals.

## Open the report

Open [India Retail Credit.pbix](report/India%20Retail%20Credit.pbix) in Power BI Desktop. The report contains an imported copy of the data. To refresh from this repository, open Power Query and update the two CSV Source steps to point to the files in [data](data/).

## Sources and scope

- **State lending** covers September 2024 through June 2026. The data includes housing, vehicles, other personal loans and personal credit cards. Geographic reporting uses the sanctioning branch's state. The quarterly reporting series excludes Regional Rural Banks. [RBI June 2026 release](https://rbi.org.in/scripts/BS_PressReleaseDisplay.aspx?prid=63477) · [BSR-1 state series mirror](https://measure.thisindianlife.today/data/credit-states-occupation/)
- **Issuer statistics** cover November 2024 through October 2026. Outstanding cards are end-of-month counts. Net additions are the change between adjacent month-end balances and include the effect of closures. [RBI monthly card statistics archive](https://www.rbi.org.in/Scripts/ATMView.aspx?Id=222)

## Figures reproduced from the included data

- **₹63.98 lakh crore** of outstanding credit across the four tracked products in June 2026, aggregating the state and union territory rows. That was **12.7%** above June 2025.
- **126.716 million** credit cards outstanding in October 2026. HDFC Bank accounted for **21.6%** of the issuer total.

Independent portfolio project. The report is unaffiliated with RBI, HDFC Bank or Paytm.
