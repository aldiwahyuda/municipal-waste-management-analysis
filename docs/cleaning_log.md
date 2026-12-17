# Cleaning Log

Data cleaning for the Municipal Waste Management dataset (Kota Lestari, fictional data, Jan 2023–Dec 2025). All cleaning was done in **Excel Power Query**. The raw files in `data/raw/` were never edited.

- Full row-level log: [`cleaning_log.csv`](cleaning_log.csv) (52 entries, readable on GitHub) and `cleaning_log.xlsx` (with summary, ETL steps, validation, and assumptions sheets).
- Every entry records the issue, the raw value, the cleaned value, the action, its status, and the rule used.

## 1. Row reconciliation

| File | Raw rows | Duplicates removed | Quarantined | Clean rows | Note |
|---|---:|---:|---:|---:|---|
| fact_waste_monthly.csv | 1,299 | 3 | 3 | 1,293 | 2 negative quantities + 1 unknown District_ID |
| waste_collection.csv | 216 | 0 | 1 | 215 | 1 unknown District_ID (D007) |
| facility_monthly_operations.csv | 432 | 0 | 0 | 432 | 2 rows above 100% capacity flagged, retained |
| district_information.csv | 6 | 0 | 0 | 6 | No changes |
| waste_category.csv | 6 | 0 | 0 | 6 | 2 labels standardized |
| waste_facility.csv | 12 | 0 | 0 | 12 | No changes |

## 2. Issues by type (52 total)

| Code | Issue type | Count | Typical action |
|---|---|---:|---|
| Q001 | Duplicate record | 3 | Removed |
| Q002 | Missing value | 10 | Recovered, filled, or left null |
| Q003 | Inconsistent text | 10 | Standardized |
| Q004 | Invalid date format | 4 | Parsed and standardized |
| Q005 | Wrong data type | 2 | Numeric part extracted |
| Q006 | Impossible value | 4 | Quarantined or flagged |
| Q007 | Referential integrity | 2 | Quarantined |
| Q008 | Reconciliation error | 4 | Landfilled recomputed |
| Q009 | Outlier | 5 | Corrected (÷10) or flagged |
| Q010 | Whitespace / casing | 8 | Standardized |

## 3. Issues by outcome

| Status | Count | Meaning |
|---|---:|---|
| Standardized | 22 | Text, case, or date format unified |
| Corrected | 9 | Value changed by a documented rule; original kept |
| Recovered | 5 | Value rebuilt from other fields |
| Quarantined | 4 | Row excluded from analysis |
| Flagged (retained) | 4 | Value kept and flagged for investigation |
| Removed | 3 | Duplicate rows dropped |
| Left null | 3 | Blank kept; no imputation |
| Filled (assumption) | 2 | Default value applied |

## 4. Examples (raw → cleaned)

| Issue | Record | Raw | Cleaned | Rule |
|---|---|---|---|---|
| Reconciliation error | WM-2023-09-D005-WC04 | Landfilled 21,766 kg | 18,890 kg | Landfilled = Collected − Recycled − Composted |
| Outlier (decimal error) | WM-2024-12-D006-WC01 | Generated 7,105,510 kg | 710,551 kg | Generated ÷ Collected above 2.5 → divide by 10; raw value kept in `Waste_Generated_KG_Raw` |
| Text date | WM-2024-08-D002-WC01 | 01/08/2024 | 2024-08-01 | Parsed with a documented locale; cross-checked with Year and Month_Number |

## 5. Quarantined rows

Excluded from analysis. The district was not guessed for unmatched keys, and negative values were not converted to positive.

| Source file | Record | Column | Raw value | Reason | Issue |
|---|---|---|---|---|---|
| fact_waste_monthly.csv | WM-2023-06-D004-WC04 | Waste_Recycled_KG | -19547 | Negative quantity | Q006-01 |
| fact_waste_monthly.csv | WM-2025-06-D002-WC05 | Waste_Landfilled_KG | -30384 | Negative quantity | Q006-02 |
| fact_waste_monthly.csv | WM-2023-04-D001-WC05 | District_ID | D009 | Unknown District_ID | Q007-01 |
| waste_collection.csv | COL-2023-04-D004 | District_ID | D007 | Unknown District_ID | Q007-02 |

## 6. Assumptions and rules

| # | Rule | Reason / impact |
|---|---|---|
| 1 | Blank Data_Source is filled with "Municipal Estimate". | Only one source appears in the file; flagged with Data_Source_Filled. |
| 2 | A missing quantity is recovered only when exactly one of Collected, Recycled, Composted, Landfilled is blank. | Reconciliation identity makes the value unambiguous; flagged with Numeric_Recovered. |
| 3 | Reconciliation tolerance is 1 kg; Landfilled is recomputed as Collected − Recycled − Composted. | Landfilled was the value that broke the identity; original kept in Waste_Landfilled_KG_Raw. |
| 4 | Generated ÷ Collected above 2.5 is treated as a decimal-entry error and divided by 10. | Normal ratio is at most about 1.8; original kept in Waste_Generated_KG_Raw. Alternative: quarantine. |
| 5 | Negative quantities are quarantined, not converted to positive. | Sign cannot be confirmed from the data. |
| 6 | Unmatched keys (D009, D007) are quarantined; the district is not guessed from Record_ID. | Referential integrity rule. |
| 7 | Rows with completed trips above scheduled trips are kept and flagged. | They stay in Total Collection Trips but are excluded from Cost per Trip and Trip Completion Rate. |
| 8 | Facility utilization above 100% is flagged, not clipped. | Reported for investigation. |
| 9 | Blank Vehicles_Available, Average_Trip_Distance_KM, and Missed_Collection_Reports stay null. | No reliable imputation rule; Excel ignores blanks in averages and sums. |
| 10 | Nov–Dec 2025 rows keep Reporting_Status = Draft. | Not a defect; note it when comparing 2025 with 2024. |
| 11 | Dates: dd/mm/yyyy is parsed as Indonesian day-first; dd-Mon-yyyy uses English month abbreviations. | Cross-checked against Year/Month_Number and Collection_Record_ID. |

## 7. Validation after cleaning

| Check | Expected | Result |
|---|---:|---:|
| Clean rows in fact_waste_monthly | 1,293 | 1,293 |
| Duplicate Record_ID | 0 | 0 |
| Negative quantities | 0 | 0 |
| Collected > Generated | 0 | 0 |
| Recycled + Composted + Landfilled ≠ Collected (>1 kg) | 0 | 0 |
| Distinct months / districts / categories | 36 / 6 / 6 | 36 / 6 / 6 |
| Rows matching the clean baseline (all five quantities) | 1,293 | 1,293 |
| Total waste generated (kg) | 473,785,853 | 473,785,853 |

Collection: 215 clean rows. Facility operations: 432 rows.
