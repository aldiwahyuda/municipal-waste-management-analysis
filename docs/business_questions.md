# Business Questions

Seven questions guided the analysis. Figures cover Jan 2023–Dec 2025 (fictional data; Nov–Dec 2025 are Draft). Dashboard E answers them interactively.

## 1. Which districts generate the highest amount of waste?

**Pusat Kota generates the most: 132.1 million kg (27.9% of the total), followed by Utara and Selatan.** It also has the highest waste per person.

| District | Waste generated (million kg) | Share | kg per person per day |
|---|---:|---:|---:|
| Pusat Kota | 132.1 | 27.9% | 0.83 |
| Utara | 84.0 | 17.7% | 0.73 |
| Selatan | 76.4 | 16.1% | 0.71 |
| Barat | 67.0 | 14.2% | 0.69 |
| Timur | 62.6 | 13.2% | 0.62 |
| Pesisir | 51.7 | 10.9% | 0.66 |

## 2. What are the most dominant waste categories?

**Organic (47.2%), Plastic (20.5%), and Other (13.2%) make up 80.8% of all waste.**

| Category | Share of waste |
|---|---:|
| Organic | 47.2% |
| Plastic | 20.5% |
| Other | 13.2% |
| Paper | 12.3% |
| Metal | 4.0% |
| Glass | 3.0% |

## 3. Is the municipality’s recycling program effective?

**Improving, but still modest.** The recycling rate rose from 14.1% to 15.9% (+1.8 points). Diversion (recycling + composting) reached 39.0% in 2025, while 61.0% of collected waste still goes to landfill.

| Rate (share of collected waste) | 2023 | 2024 | 2025 |
|---|---:|---:|---:|
| Recycling | 14.1% | 15.0% | 15.9% |
| Composting | 20.2% | 21.7% | 23.0% |
| Diversion | 34.3% | 36.7% | 39.0% |
| Landfill | 65.7% | 63.3% | 61.0% |

- Recycling rate by category: Metal 66.8%, Glass 50.4%, Paper 42.8%, **Plastic 24.4%**, Organic 1.1%, Other 1.1%. Plastic is the largest gap, because it is 20.5% of waste.
- Recycling rate by district: Pusat Kota 19.3%, Utara 15.1%, Selatan 14.2%, Barat 14.0%, Pesisir 10.3%, Timur 9.8%.
- The data does not describe the program itself, so the finding is a change in rates, not proof that a program worked.

## 4. Which districts have the highest landfill dependency?

**Pesisir (73.6% of collected waste) and Timur (70.1%).** The lowest is Pusat Kota (58.2%). The city rate is 63.3%.

| District | Landfill rate |
|---|---:|
| Pesisir | 73.6% |
| Timur | 70.1% |
| Barat | 64.8% |
| Selatan | 63.1% |
| Utara | 61.3% |
| Pusat Kota | 58.2% |

Pusat Kota sends the most waste to landfill in kilograms (28.2% of the total) because it is the largest district, but its dependency is the lowest.

## 5. How much waste remains uncollected?

**74.7 million kg (15.8% of waste generated). Timur and Pesisir hold 42.9% of it**, although they produce only 24.1% of the waste.

| District | Uncollected (million kg) | Share of uncollected | Collection rate |
|---|---:|---:|---:|
| Timur | 16.4 | 21.9% | 73.8% |
| Pesisir | 15.6 | 20.9% | 69.7% |
| Barat | 12.5 | 16.7% | 81.4% |
| Selatan | 11.2 | 15.0% | 85.3% |
| Pusat Kota | 9.9 | 13.3% | 92.5% |
| Utara | 9.1 | 12.2% | 89.1% |

Uncollected waste is not necessarily illegally dumped; the data does not say where it goes. The collection rate improved from 82.9% (2023) to 85.5% (2025).

## 6. Is waste generation increasing faster than waste processing capacity?

**Yes.** Generation grows 3.3% per year, while nominal processing capacity changes 0.2% per year. Processed volume grew 4.7% per year, so utilization rose from 71.0% to 77.5%.

| | 2023 | 2024 | 2025 | Annual growth |
|---|---:|---:|---:|---:|
| Waste generated (million kg) | 152.8 | 157.9 | 163.1 | 3.3% |
| Waste collected (million kg) | 126.7 | 133.0 | 139.5 | 4.9% |
| Nominal capacity (million kg) | 174.5 | 175.5 | 175.3 | 0.2% |
| Processed (million kg) | 124.0 | 131.4 | 135.7 | 4.7% |
| Facility utilization | 71.0% | 74.8% | 77.5% | |

Utilization by facility type, 2023 → 2025: Recycling 62.8% → 77.7%, Composting 61.8% → 77.5%, Landfill 76.4% → 77.4%. Nominal capacity is daily capacity × operating days; the data shows no capacity expansion.

## 7. Which districts should be prioritized for waste management improvement?

**Pesisir and Timur.** The priority score ranks each district on five indicators (rank 1 is the worst) and sums the ranks. A lower score means higher urgency. Equal weights are used and district size is ignored.

| District | Collection rate | Uncollected (million kg) | Completion rate | Cost per trip (IDR) | Missed per 100 trips | Score | Priority |
|---|---:|---:|---:|---:|---:|---:|---:|
| Pesisir | 69.7% | 15.6 | 86.9% | 531,293 | 13.7 | 7 | 1 |
| Timur | 73.8% | 16.4 | 89.4% | 559,422 | 9.6 | 8 | 2 |
| Barat | 81.4% | 12.5 | 93.7% | 500,699 | 7.8 | 15 | 3 |
| Selatan | 85.3% | 11.2 | 96.6% | 486,214 | 5.3 | 20 | 4 |
| Utara | 89.1% | 9.1 | 98.1% | 466,179 | 4.1 | 26 | 5 |
| Pusat Kota | 92.5% | 9.9 | 99.8% | 449,897 | 2.3 | 29 | 6 |

Months with a lower collection rate tend to have more missed reports (r = −0.76). That is an association, not proof of cause.
