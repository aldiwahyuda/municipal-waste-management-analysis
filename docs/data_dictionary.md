# Data Dictionary

Municipal Waste Management dataset, Kota Lestari (**fictional data**, Jan 2023–Dec 2025). All weights are in kilograms (kg), all costs in Indonesian rupiah (IDR), all dates in `yyyy-mm-dd` (first day of the month) unless noted. Files are UTF-8 CSV with a comma delimiter and a dot as the decimal separator.

## Table relationships

| From (many) | Column | To (one) | Column |
|---|---|---|---|
| fact_waste_monthly | District_ID | district_information | District_ID |
| fact_waste_monthly | Waste_Category_ID | waste_category | Waste_Category_ID |
| fact_waste_monthly | Month_Start | dim_date (model only) | Month_Start |
| waste_collection | District_ID | district_information | District_ID |
| waste_collection | Month_Start | dim_date | Month_Start |
| facility_monthly_operations | Facility_ID | waste_facility | Facility_ID |
| facility_monthly_operations | Month_Start | dim_date | Month_Start |

Fact tables are never joined to each other. They share dimensions only.

## Raw files (`data/raw/`)

### district_information.csv (dimension, 6 rows)
| Column | Type | Description |
|---|---|---|
| District_ID | Text | Primary key (D001–D006) |
| District_Name | Text | Pusat Kota, Utara, Selatan, Timur, Barat, Pesisir |
| Population | Integer | Residents (600,000 in total) |
| Area_KM2 | Decimal | District area in square kilometres |
| Urban_Profile | Text | Dense urban, Residential, Mixed residential, Peri-urban, Coastal |
| Income_Profile | Text | Mixed, Middle, Lower-middle |
| Is_Coastal | Boolean | TRUE for Pesisir |

### waste_category.csv (dimension, 6 rows)
| Column | Type | Description |
|---|---|---|
| Waste_Category_ID | Text | Primary key (WC01–WC06) |
| Waste_Category | Text | Organic, Plastic, Paper, Metal, Glass, Other |
| Typical_Treatment | Text | Composting, Recycling, or Landfill |
| Recyclability_Group | Text | Biodegradable, Recyclable, Residual |

### fact_waste_monthly.csv (fact, 1,299 raw rows; grain: month × district × category)
| Column | Type | Description |
|---|---|---|
| Record_ID | Text | Primary key, `WM-yyyy-mm-Dxxx-WCxx` |
| Month_Start | Date | First day of the reporting month |
| Year, Month_Number | Integer | Calendar parts of Month_Start |
| District_ID | Text | Foreign key to district_information |
| Waste_Category_ID | Text | Foreign key to waste_category |
| Waste_Generated_KG | Decimal | Estimated waste generated |
| Waste_Collected_KG | Decimal | Waste collected (not above generated) |
| Waste_Recycled_KG | Decimal | Collected waste sent to recycling |
| Waste_Composted_KG | Decimal | Collected waste composted |
| Waste_Landfilled_KG | Decimal | Collected waste sent to landfill |
| Data_Source | Text | Source of the estimate (Municipal Estimate) |
| Reporting_Status | Text | Final, or Draft for Nov–Dec 2025 |

Rule: Recycled + Composted + Landfilled = Collected.

### waste_collection.csv (fact, 216 raw rows; grain: month × district)
| Column | Type | Description |
|---|---|---|
| Collection_Record_ID | Text | Primary key, `COL-yyyy-mm-Dxxx` |
| Month_Start | Date | First day of the month |
| District_ID | Text | Foreign key to district_information |
| Collection_Trips | Integer | Completed collection trips |
| Scheduled_Trips | Integer | Planned trips |
| Vehicles_Available | Integer | Vehicles available in the month |
| Collection_Cost_IDR | Decimal | Collection cost in IDR |
| Missed_Collection_Reports | Integer | Citizen reports of missed collection |
| Average_Trip_Distance_KM | Decimal | Average trip distance |

### waste_facility.csv (dimension, 12 rows)
| Column | Type | Description |
|---|---|---|
| Facility_ID | Text | Primary key (F001–F012) |
| Facility_Name | Text | Facility name |
| Facility_Type | Text | Recycling, Composting, or Landfill |
| District_ID | Text | District where the facility is located |
| Daily_Capacity_KG | Decimal | Nominal daily processing capacity |
| Operating_Status | Text | Active or Maintenance |
| Start_Operation_Date | Date | Date operation started |

### facility_monthly_operations.csv (fact, 432 rows; grain: month × facility)
| Column | Type | Description |
|---|---|---|
| Facility_Month_ID | Text | Primary key, `FMO-Fxxx-yyyy-mm` |
| Month_Start | Date | First day of the month |
| Facility_ID | Text | Foreign key to waste_facility |
| Incoming_Waste_KG | Decimal | Waste received |
| Processed_Waste_KG | Decimal | Waste processed |
| Rejected_Waste_KG | Decimal | Waste rejected (Incoming = Processed + Rejected) |
| Operating_Days | Integer | Days operated in the month |
| Downtime_Hours | Decimal | Hours of downtime |

### data_quality_issue_log.csv (52 rows)
Issue_ID, File_Name, Record_ID, Column_Name, Issue_Type, Issue_Description, Suggested_Action. It lists the intentional data problems found during cleaning (see [cleaning_log.md](cleaning_log.md)).

## Columns added during ETL (`data/processed/` and the workbook)

| Table | Column | Description |
|---|---|---|
| fact_waste_monthly_clean | Month_Name | Month name from Month_Start |
| | Uncollected_Waste_KG | Generated − Collected |
| | Collection_Rate | Collected ÷ Generated (row level; recompute from totals when aggregating) |
| | District_Recovered, Numeric_Recovered, Data_Source_Filled | Flags for values rebuilt or filled during cleaning |
| | Recon_Corrected, Outlier_Corrected | Flags for values changed by a documented rule |
| | Waste_Generated_KG_Raw, Waste_Landfilled_KG_Raw | Original values before correction |
| fact_waste_collection_clean | Is_Trips_Anomaly | Yes when completed trips exceed scheduled trips |
| | Trips_Text_Fixed, Collection_Trips_Raw | Flag and original text for trips converted from text |
| fact_facility_operations_clean | Monthly_Nominal_Capacity_KG | Daily capacity × operating days |
| | Capacity_Utilization_Rate | Processed ÷ nominal capacity |
| | Is_Over_Capacity | Yes when utilization is above 100% |
| | Throughput_Mismatch | Yes when Incoming ≠ Processed + Rejected (over 1 kg) |
| dim_date | Month_Start, Year, Month, Month_Name, Quarter, Days in Month | 36 month starts (Jan 2023–Dec 2025) |
| etl_quarantine | Source_File, Record_Key, Reject_Reason | Rows excluded from analysis |
