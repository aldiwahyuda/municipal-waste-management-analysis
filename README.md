# Municipal Waste Management Analytics, Kota Lestari (2023–2025)

An end-to-end analytics project built in **Excel (Power Query, Data Model, PivotTables, slicers)**. It cleans a deliberately messy municipal waste dataset, builds a star-schema model with 22 KPIs, and answers seven business questions through interactive dashboards.

> **The dataset is fictional.** It was generated from a project brief for practice and portfolio use. The figures are not official statistics and say nothing about a real city.

## Business problem

The municipality of Kota Lestari wants to understand how much waste it produces, how much is collected and recycled, how much still goes to landfill, and where to improve. The analysis answers:

1. Which districts generate the highest amount of waste?
2. What are the most dominant waste categories?
3. Is the municipality’s recycling program effective?
4. Which districts have the highest landfill dependency?
5. How much waste remains uncollected?
6. Is waste generation increasing faster than waste processing capacity?
7. Which districts should be prioritized for waste management improvement?

## Dataset

| File | Rows (raw) | Content |
|---|---:|---|
| fact_waste_monthly.csv | 1,299 | Waste generated, collected, recycled, composted, landfilled by district, category, month |
| waste_collection.csv | 216 | Trips, cost, vehicles, missed reports by district and month |
| facility_monthly_operations.csv | 432 | Incoming, processed, rejected waste and operating days by facility and month |
| district_information.csv, waste_category.csv, waste_facility.csv | 6 / 6 / 12 | Dimension tables |
| data_quality_issue_log.csv | 52 | Intentional data problems found during cleaning |

Scope: 6 districts, 6 waste categories, 12 facilities, 36 months (Jan 2023–Dec 2025), 600,000 residents. See the [data dictionary](docs/data_dictionary.md).

## Workflow

**Extract** (import CSVs as text) → **Clean** (Power Query) → **Transform** (derived columns, flags, date table) → **Model** (4 dimensions, 3 fact tables, 7 relationships) → **KPIs** (22 measures) → **Dashboards** (slicers).

## Data quality

52 issues in 10 types were found and documented: duplicates, missing values, inconsistent text, invalid dates, wrong data types, negative values, unmatched keys, reconciliation errors, outliers, and stray whitespace. The fact table went from 1,299 to **1,293** rows; 4 rows were quarantined across files. Every change is traceable in the [cleaning log](docs/cleaning_log.md) ([CSV](docs/cleaning_log.csv)).

## Data model and KPIs

12 KPIs from the brief (collection, recycling, composting, and landfill rates, waste per capita, and others) plus 10 additional ones (diversion rate, facility utilization, cost per trip, trip completion rate, and others). Rates are always recomputed from totals, never averaged. See [KPI definitions](docs/kpi_definitions.md).

## Key findings

- **Generation:** 473.8 million kg over 36 months, growing about 3.3% per year. Organic is 47.2% of waste. Pusat Kota produces 27.9% and the most per person (0.83 kg/day).
- **Collection:** 84.2% collected (82.9% in 2023, 85.5% in 2025). 74.7 million kg is uncollected, and **Timur and Pesisir hold 42.9% of it** while producing 24.1% of the waste.
- **Recycling:** the rate rose from 14.1% to 15.9%; diversion (recycling + composting) reached 39.0% in 2025. Plastic is recycled at only 24.4%.
- **Landfill:** the landfill rate fell from 65.7% to 61.0%, but landfill volume still grows about 1.1% per year. Pesisir (73.6%) is the most dependent.
- **Capacity:** generation grows 3.3% per year while nominal processing capacity changes 0.2%; utilization rose from 71.0% to 77.5%.
- **Priority:** Pesisir and Timur rank highest for improvement. Full answers: [business questions](docs/business_questions.md).

## Dashboards

| | |
|---|---|
| ![Waste Generation](dashboards/dashboard_A_generation.png) | ![Recycling Performance](dashboards/dashboard_B_recycling.png) |
| ![Landfill and Disposal](dashboards/dashboard_C_landfill.png) | ![Collection Efficiency](dashboards/dashboard_D_collection.png) |

![Business Questions](dashboards/dashboard_E_business_questions.png)

A slide deck is in [`presentation/`](presentation/).

## Recommendations

1. Prioritize collection improvements in Pesisir and Timur (collection rates 69.7% and 73.8%, against 92.5% in Pusat Kota).
2. Expand processing capacity or extend operating days: generation grows 3.3% per year against 0.2% for capacity.
3. Target plastic recycling: 20.5% of waste, only 24.4% recycled.
4. Compost more organic waste in landfill-heavy districts: Organic is 39.3% of landfilled waste.
5. Close the data gaps: cost per ton, emissions, and landfill remaining life are not in the data.

## Limitations

- Fictional data; Nov–Dec 2025 have Draft status.
- Outliers were corrected by a documented rule (divide by 10); quarantining them is the alternative.
- The priority score uses equal weights and ignores district size.
- Capacity is nominal; correlations show association, not cause.
- Uncollected waste is not necessarily illegal dumping.

## How to use the workbook

1. Open `workbook/Municipal_Waste_Management.xlsx` in Excel desktop (the Data Model and slicers need it).
2. To refresh, update the file path in each `stg_` query to your local `data/raw` folder (Data → Queries & Connections → edit the Source step), then Data → Refresh All.
3. Use the slicers on each dashboard sheet. Charts that show districts, categories, or years on an axis ignore the matching slicer.

## Repository structure

```
├── README.md
├── data/
│   ├── raw/                 CSV files and the data quality issue log
│   └── processed/           cleaned tables exported from Power Query
├── docs/                    data dictionary, KPI definitions, cleaning log, business questions
├── workbook/                Excel workbook with queries, Data Model, and dashboards
├── dashboards/              dashboard screenshots
└── presentation/            slide deck (PPTX and PDF)
```
