# KPI Definitions

All KPIs are **measures** in the Excel Data Model, so they respond to slicers and are always recomputed from totals. **Never average monthly rates**; for any period, divide the summed numerator by the summed denominator. Values below cover Jan 2023–Dec 2025 with no filter.

## KPIs from the project brief (12)

| KPI | Definition | Unit | Value |
|---|---|---|---:|
| Total Waste Generated | SUM(Waste_Generated_KG) | kg | 473,785,853 |
| Total Waste Collected | SUM(Waste_Collected_KG) | kg | 399,068,197 |
| Total Recycled | SUM(Waste_Recycled_KG) | kg | 60,005,124 |
| Total Composted | SUM(Waste_Composted_KG) | kg | 86,592,615 |
| Total Landfilled | SUM(Waste_Landfilled_KG) | kg | 252,470,458 |
| Uncollected Waste | Generated − Collected | kg | 74,717,656 |
| Collection Rate | Collected ÷ Generated | % | 84.2% |
| Recycling Rate | Recycled ÷ Collected | % | 15.0% |
| Composting Rate | Composted ÷ Collected | % | 21.7% |
| Landfill Rate | Landfilled ÷ Collected | % | 63.3% |
| Waste per Capita per Day | Generated ÷ population ÷ days in period | kg/person/day | 0.72 |
| Treatment Reconciliation | Recycled + Composted + Landfilled − Collected | kg | 0 |

## Additional KPIs (10)

| KPI | Definition | Unit | Value |
|---|---|---|---:|
| Diversion Rate | (Recycled + Composted) ÷ Collected | % | 36.7% |
| Landfill per Capita per Day | Landfilled ÷ population ÷ days in period | kg/person/day | 0.38 |
| Facility Utilization | SUM(Processed_Waste_KG) ÷ SUM(Monthly_Nominal_Capacity_KG) | % | 74.4% (all facilities); 76.9% (landfill only) |
| Rejection Rate | Rejected ÷ Incoming (facility level) | % | 2.1% (all); recycling about 6.8% |
| Total Collection Trips | SUM(Collection_Trips) | trips | 59,431 |
| Missed Collection Reports | SUM(Missed_Collection_Reports) | reports | 3,643 |
| Cost per Trip | SUM(cost) ÷ SUM(trips), excluding rows flagged Is_Trips_Anomaly | IDR | 490,017 |
| Trip Completion Rate | SUM(completed trips) ÷ SUM(scheduled trips), excluding flagged rows | % | 95.0% |
| Collected kg per Trip | Total Waste Collected ÷ Total Collection Trips | kg/trip | 6,715 |
| Missed per 100 Trips | Missed reports ÷ Total Collection Trips × 100 | reports | 6.1 |

That is 22 measures in total.

## How to read them

- **Collection rate and recycling rate are different things.** A district can collect most of its waste and still recycle little.
- **Recycling rate depends on composition.** Metal and glass recycle at high rates, plastic does not, and organic waste is composted rather than recycled. Compare **diversion rate** across groups.
- **Landfill rate is based on collected waste.** Uncollected waste is not counted, and its fate is unknown. It is not necessarily illegal dumping.
- **Waste per capita** uses a fixed population per district, so changes reflect volume, not behaviour.
- **Facility utilization** uses nominal capacity (daily capacity × operating days). The data shows no capacity expansion.
- **Collected kg per Trip** is a descriptive ratio. Trips were scheduled from volume, so do not infer collected weight from trips.
- **Cost per Trip and Trip Completion Rate** exclude two rows where completed trips exceed scheduled trips. Those rows remain in Total Collection Trips.

## Slicer behaviour

Charts that show districts, categories, or years on their axis ignore the matching slicer. Category does not apply to collection and facility measures, because those tables have no category.
