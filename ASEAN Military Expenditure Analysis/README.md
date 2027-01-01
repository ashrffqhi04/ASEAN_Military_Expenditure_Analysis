# ASEAN Military Expenditure Analysis (2000–2025)

This project analyzes defence spending across all 11 ASEAN member states from 2000 to 2025 using the [Stockholm International Peace Research Institute (SIPRI)](https://www.sipri.org/databases/milex) Military Expenditure Database. Built in Microsoft Excel and aligned with UN Sustainable Development Goal (SDG) 16 (Peace, Justice, and Strong Institutions), the workbook standardizes multi-tab public SIPRI records into a long-format dataset, descriptive statistics, 2026–2030 OLS forecasts, and an interactive dashboard.

---

## Dashboard Preview

![ASEAN Military Expenditure 4-Act Dashboard](images/01_dashboard_overview.png)
*4-Act dashboard showing 2024–2025 KPI cards, regional spending by nation, regional total vs. Core 7 peers, 2000–2024 real spending growth, and a country dropdown spotlight.*

---

## Project Objectives

1. Quantify 26-year military expenditure trajectories (2000–2025, in constant 2024 US$) alongside fiscal burden metrics (% of GDP, % of government spending, and per-capita spending).
2. Compare military spending growth against implied GDP growth (`Base = 100` index) across all 11 ASEAN member states using linked Excel charts and Country slicers.
3. Project 2026–2030 baseline spending trends with Ordinary Least Squares (OLS) linear regression, while flagging missing-data ranges and weak linear fits.

---

## Dataset & Preprocessing

The dataset covers all 11 ASEAN member states (*Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore, Thailand, Timor-Leste, Vietnam*) over 26 years (2000–2025), totaling 286 country-year records.

We extracted Southeast Asia records from five SIPRI worksheets (*Constant 2024 US$*, *Current US$*, *Share of GDP*, *Per Capita*, and *Share of Government Spending*) and reshaped them into one long-format table (`Extracted Asean`, also exported as [`data/asean_milex_cleaned_2000_2025.csv`](data/asean_milex_cleaned_2000_2025.csv)). During cleaning, we standardized country names (`Timor-Leste`, `Vietnam`), mapped `ISO3` codes from [IBAN Country Codes](https://www.iban.com/country-codes), tagged `ASEAN_Member_Group` (`ASEAN-10` vs. `ASEAN-11`), and converted SIPRI formatting and symbols into explicit `Data_Status` (*Reported*, *SIPRI Estimate*, *Highly Uncertain*, *Unavailable*, *Not Independent*) and `Budget_Basis` (*Adopted Budget* vs. *Actual Expenditure*) columns.

Out of 286 country-year records, 28 (9.8%) have missing military expenditure values. Six countries (*Cambodia, Indonesia, Malaysia, Philippines, Singapore, Thailand*) have complete 2000–2025 coverage; the remaining five have truncated or gapped series (*Laos* ends in 2013, *Myanmar* lacks 2006–2011 and 2025, *Timor-Leste* begins in 2005, *Vietnam* begins in 2003, and *Brunei* lacks 2025).

---

## Key Analytical Findings

### 1. Descriptive Analysis (2000–2025)

Regional defence spending in constant 2024 US$ remains heavily concentrated among the largest budgets. Singapore stayed the highest absolute spender throughout the period, rising from $8,733.5M in 2000 to $16,900.5M in 2025 (+93.5%, CAGR 2.68%). Indonesia recorded the largest dollar increase among developing peers, rising from $2,354.6M to $15,329.5M (+551.0%, CAGR 7.78%), alongside rapid growth in Vietnam (+446.4%, 2003–2025) and Myanmar (+612.4%, 2000–2024). Malaysia rose moderately from $2,099.8M to $4,546.1M (+116.5%, CAGR 3.14%), while Laos declined by 33.5% through its last available record in 2013.

Fiscal burden metrics differ sharply from raw dollar totals. Singapore carried the heaviest average burden across all three measures (3.45% of GDP, 24.92% of government spending, and $1,706.8 per capita), followed by Myanmar (3.13% of GDP, 16.05% of government spending) and Brunei (2.98% of GDP, $907.1 per capita). Indonesia, despite ranking second in total dollars, maintained the second-lowest average GDP share in ASEAN (0.76%), behind only Laos (0.38%).

Comparing end-period military spending indices against implied GDP indices (`Base = 100`) shows that 7 of the 11 ASEAN nations (*Brunei, Cambodia, Laos, Malaysia, Philippines, Singapore, Thailand*) expanded defence budgets more slowly than their economies. Only 4 nations (*Myanmar, Indonesia, Timor-Leste, Vietnam*) grew defence spending faster than implied GDP.

### 2. Predictive Analysis (2026–2030 OLS Linear Projections)

To prevent missing values from skewing regression slopes, we fitted each country's OLS model (`FORECAST`, `SLOPE`, `RSQ`) strictly to its contiguous valid historical range:

- Five nations show strong linear upward trends (R² ≥ 0.80): Vietnam (R² = 0.92, +$359.4M/yr), Indonesia (R² = 0.91, +$426.0M/yr), the Philippines (R² = 0.90, +$145.0M/yr), Cambodia (R² = 0.89, +$28.0M/yr), and Singapore (R² = 0.81, +$226.9M/yr). Baseline 2030 OLS projections place Singapore at $15,428.3M, Indonesia at $14,080.5M, and Vietnam at $11,600.7M. For Singapore and Indonesia, the 2030 linear trend sits below 2025 actuals because spending jumped sharply above their 26-year trend lines in 2024–2025.
- Three series exhibit weak linear fits (R² < 0.25): Malaysia (R² = 0.18), Myanmar (R² = 0.04, fitted on post-gap 2012–2024 data), and Timor-Leste (R² = 0.02), reflecting irregular procurement cycles, fiscal tightening, or political instability.
- Truncated series are explicitly marked in the forecast table as `Caution: Ended 2013` (Laos) and `Caution: Ended 2024` (Brunei and Myanmar), so those extrapolations are not treated as active policy forecasts.

### Country Summary Table

| Country | Valid Range | Latest Milex (2024 $M) | % Change | CAGR | Avg % GDP | Avg % Govt | Avg Per Capita ($) | 2030 Forecast ($M) | R² | Series Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Brunei | 2000–2024 | 560.3 | +58.6% | 1.94% | 2.98% | 8.90% | 907.1 | 533.8 | 0.62 | Caution: Ended 2024 |
| Cambodia | 2000–2025 | 716.3 | +282.4% | 5.51% | 1.37% | 8.63% | 19.6 | 874.7 | 0.89 | Active (Good Fit) |
| Indonesia | 2000–2025 | 15,329.5 | +551.0% | 7.78% | 0.76% | 4.28% | 23.6 | 14,080.5 | 0.91 | Active (Good Fit) |
| Laos | 2000–2013 | 21.8 | -33.5% | -3.09% | 0.38% | 2.18% | 2.5 | 2.5 | 0.76 | Caution: Ended 2013 |
| Malaysia | 2000–2025 | 4,546.1 | +116.5% | 3.14% | 1.53% | 5.76% | 124.4 | 4,354.0 | 0.18 | Active (Low Fit) |
| Myanmar | 2000–2024 | 4,651.9 | +612.4% | 8.53% | 3.13% | 16.05% | 165.1 | 3,705.1 | 0.04 | Caution: Ended 2024 |
| Philippines | 2000–2025 | 6,299.7 | +149.9% | 3.73% | 1.26% | 6.17% | 30.2 | 6,301.7 | 0.90 | Active (Good Fit) |
| Singapore | 2000–2025 | 16,900.5 | +93.5% | 2.68% | 3.45% | 24.92% | 1,706.8 | 15,428.3 | 0.81 | Active (Good Fit) |
| Thailand | 2000–2025 | 5,565.9 | +62.8% | 1.97% | 1.28% | 6.04% | 65.9 | 7,766.6 | 0.71 | Active (Good Fit) |
| Timor-Leste | 2005–2025 | 47.5 | +138.0% | 4.43% | 2.41% | 2.76% | 26.0 | 46.6 | 0.02 | Active (Low Fit) |
| Vietnam | 2003–2025 | 10,914.3 | +446.4% | 8.02% | 2.14% | 9.29% | 52.6 | 11,600.7 | 0.92 | Active (Good Fit) |

---

## Visual Analytics

![Comparative Data Visualization Sheet](images/02_defence_burden_charts.png)
*Summary table with a Country slicer linked to three comparative charts: Latest vs. 2030 Forecast, Average Defence Burden (% of GDP vs. % of Govt Spending), and Military Spending vs. Implied GDP Growth.*

![Predictive Analysis Forecast Table](images/03_predictive_forecast_table.png)
*2026–2030 OLS regression outputs with annual trend slope, goodness-of-fit (R²), series status, and gap status flags.*

---

## Tools & Methods

All data restructuring, statistical summaries, regression models, and visuals were built natively in Microsoft Excel using structured tables, `COUNTIFS`, `AVERAGEIF`, `SUMIFS`, array-filtered `MEDIAN` and `STDEV.S`, CAGR formulas, OLS regression functions (`FORECAST`, `SLOPE`, `RSQ`), Country slicers, and data-validation dropdown controls.

---

## Repository Structure

```text
asean-military-expenditure-analysis/
├── .gitignore
├── README.md
├── data/
│   └── asean_milex_cleaned_2000_2025.csv         # Clean ASEAN long-format dataset (286 rows)
├── excel/
│   └── ASEAN_Military_Expenditure_Dashboard.xlsx # Full Excel analytics workbook and dashboard
├── report/
│   └── ASEAN_Military_Expenditure_Report.pdf     # Full project report
└── images/
    ├── 01_dashboard_overview.png
    ├── 02_defence_burden_charts.png
    └── 03_predictive_forecast_table.png
```

---

## Data Attribution & Fair Use

- Stockholm International Peace Research Institute (SIPRI). *SIPRI Military Expenditure Database 2026*, https://www.sipri.org/databases/milex (`DOI: 10.55163/CQGC9685`).
- IBAN. *Country Codes Alpha-2 & Alpha-3*, https://www.iban.com/country-codes.

In accordance with SIPRI's fair-use policy (which permits non-commercial reproduction of up to 10% of the database, defined as 3,500 data units), this repository publishes only the cleaned 11-country ASEAN subset (`data/asean_milex_cleaned_2000_2025.csv`) and excludes the full global SIPRI raw workbook.
