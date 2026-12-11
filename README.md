# India CPI & Inflation Analysis

![India CPI dashboard overview](dashboard.png)

![Oil price correlations and key insights](dashboard2.png)

An Excel case study of India's Consumer Price Index (CPI), food inflation, inflation around the onset of COVID-19, and the relationship between crude oil prices and selected CPI categories.

[Download the Excel workbook](India_CPI_Inflation_Analysis.xlsx.xlsx) and open the DASHBOARD sheet for the KPI cards, charts, and summary insights.

## Data sources

| Data | Coverage used | Source |
|---|---|---|
| Monthly all-India CPI | Source sheet covers January 2013 to May 2023. National analysis uses the combined rural and urban series. | [MoSPI CPI data warehouse](https://cpi.mospi.gov.in/Default1.aspx) |
| Indian Basket crude oil FOB prices | January 2021 to May 2023 | [PPAC Indian Basket prices](https://ppac.gov.in/prices/international-prices-of-crude-oil) |

The workbook does not record the exact source extracts, retrieval dates, or oil price unit. The oil analysis uses percentage changes in prices from the same series.

## Data cleaning and project workflow

1. **Organize the inputs.** Keep the CPI input sheet alongside the working and summary tabs. Use the existing RURAL+URBAN series for national analysis. Align CPI and oil observations by calendar year and month.
2. **Handle unavailable comparisons.** Retain missing markers when a prior period is unavailable in the analysis table. June 2022 is the food baseline, January 2021 is the oil baseline, and 2017 is the baseline for the annual chart. Exclude unavailable rates from period averages and charts.
3. **Document derived CPI values.** The input sheet already contains averages and other formula-derived values. Q2 estimates April 2019 general CPI by averaging March and May. Some April and May 2020 CPI values are also formula-derived. The original workbook has no complete cleaning log, so these values should be reconciled with official observations or published estimates before they are used for further research.
4. **Q1 — Compare May 2023 CPI categories.** Select the combined-sector May 2023 observation and organize category indexes for comparison. CPI index levels measure price movements relative to a base period. Official basket weights come from a separate weighting table.
5. **Q2 — Examine annual inflation.** Average the monthly General Index by year and calculate percentage changes between annual averages. The workbook input ends in May 2023. For a comparable 2023 estimate, use January–May in both years.
6. **Q3 — Analyze monthly food inflation.** Use the Food and Beverages index from June 2022 through May 2023. Divide each index by the prior month's index and subtract one. Compare the June and May endpoints for individual food categories in index points.
7. **Q4 — Compare inflation around COVID-19 onset.** Calculate monthly year-over-year changes for headline CPI, Food and Beverages, Fuel and Light, and Health. Average the available observations for January 2019–February 2020 and March 2020–February 2021. The windows contain 13 and 11 numeric observations, respectively, after omitting unavailable rates.
8. **Q5 — Examine oil correlations.** Align monthly changes in Indian Basket crude oil prices and six CPI categories, then use Pearson correlation over 28 matched observations from February 2021 to May 2023.
9. **Build the dashboard.** Bring together the KPI cards, CPI and food trends, COVID period comparison, and oil correlation chart.

## Key findings

- **2022 had the highest full-year inflation rate shown, at 6.62%.**
- **Food and Beverages CPI reached 179.1 in May 2023.** In the food trend shown, monthly inflation peaked at 1.01% in October 2022 and fell to −1.35% in December 2022.
- **Headline inflation averaged 4.28% before COVID-19 onset and 5.74% in the subsequent window**, a difference of 1.46 percentage points. The comparison describes the observed periods and does not estimate a causal effect.
- **Transport and Communication had the highest positive correlation with oil price changes among the six categories**, at 0.508. These are descriptive, same-month associations.

## Workbook guide

| Sheets | Role |
|---|---|
| CPI input sheet | Monthly CPI data by sector, year, and month |
| Q1 info–Q4 info | Working data and intermediate calculations |
| Q1–Q5 | Analysis tables and charts |
| DASHBOARD | KPI cards, charts, and short interpretations |

## Reproducibility and limitations

Several intermediate CPI tables use values copied from the input worksheet, so refreshing the input data also requires refreshing those tables. The annual and COVID results depend on the workbook's available and derived CPI observations. The oil analysis covers six categories and 28 matched changes. Reconcile the input extracts with the original sources before using the results for research or adding raw files to a public repository.
