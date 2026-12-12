# Calculation Register

**Workbook:** `Bike_Sharing_Draft.twbx`
**Data source:** relationship between `hour.csv` and `day.csv` on `dteday` (Tableau Public)
**Last updated:** end of Day 3

*Field names are shown as they appear in Tableau, for example `Cnt (Day.Csv)` for the day table's `cnt`. Use the hour table's fields for hourly charts and the day table's fields for daily charts, and do not mix the two in one view.*

## 1. Calculated fields (Day 3)

| ID | Field name | Final formula | Type | Table | Purpose | Test | Status |
|---|---|---|---|---|---|---|---|
| C01 | Year Label | `STR(YEAR([dteday]))` | Row-level (date) | hour | Readable year | Shows 2011 and 2012 only | Built |
| C02 | Season Label | `CASE [season] WHEN 1 THEN "Winter" WHEN 2 THEN "Spring" WHEN 3 THEN "Summer" WHEN 4 THEN "Fall" END` | Row-level (string) | hour | Readable season, labelled by date (see DQ-12) | 4 values, no nulls. Winter = Dec 21 to Mar 20 | Built |
| C03 | Weekday Name | `CASE [weekday] WHEN 0 THEN "Sunday" WHEN 1 THEN "Monday" WHEN 2 THEN "Tuesday" WHEN 3 THEN "Wednesday" WHEN 4 THEN "Thursday" WHEN 5 THEN "Friday" WHEN 6 THEN "Saturday" END` | Row-level (string) | hour | Readable weekday (dataset uses 0 = Sunday) | Matches `DATENAME('weekday',[dteday])` | Built |
| C04 | Day Type | `IF [holiday]=1 THEN "Holiday" ELSEIF [workingday]=1 THEN "Working Day" ELSE "Weekend" END` | Row-level (logical) | hour | Compare working days, weekends and holidays | Distinct days: Working 500, Weekend 210, Holiday 21 | Built |
| C05 | Weather Label | `CASE [weathersit] WHEN 1 THEN "Clear" WHEN 2 THEN "Mist/Cloudy" WHEN 3 THEN "Light Rain/Snow" WHEN 4 THEN "Heavy Rain/Snow" END` | Row-level (string) | hour | Readable weather for hourly charts | 4 labels | Built |
| C06 | Temp °C | `[temp] * 41` | Row-level (numeric) | hour | Real temperature | Range about 0.8 to 41 | Built |
| C07 | Feels-Like °C | `[atemp] * 50` | Row-level (numeric) | hour | Real feels-like temperature | Range 0 to 50 (see DQ-11) | Built |
| C08 | Wind Speed | `[windspeed] * 67` | Row-level (numeric) | hour | Real wind speed (units not stated in the dataset) | Max about 57 | Built |
| C09 | Humidity % | `IF [hum] > 0 THEN [hum] * 100 END` | Row-level (logical + numeric) | hour | Real humidity, zeros excluded (DQ-02) | 22 hourly nulls, all on 2011-03-10 | Built |
| C10 | Peak Hour Flag | `([hr] >= 7 AND [hr] <= 9) OR ([hr] >= 16 AND [hr] <= 19)` | Row-level (logical) | hour | Mark commute hours | True for hours 7, 8, 9, 16, 17, 18, 19 | Built. Decision: keep formula, change BRD wording to "hours 7–9 and 16–19". |
| C11 | Casual Share % | `SUM([casual]) / SUM([cnt])` | Aggregate | hour | Share of casual riders | Overall = 18.8% | Built and checked (KPI sheet matched 18.8%) |
| C12 | Casual Share (row-level) | `[casual] / [cnt]` | Row-level | hour | Used only to compare with C11 | See section 3 | Built |
| C13 | Temp °C (bin) | Bins of `Temp °C`, size 5 | Bin | hour | Temperature ranges for hourly charts | Bins start at 0 | Built. Decision: the casual-share chart excludes the 40 °C bin (2 hours of data). |
| C14 | Weather Label (group) | Group of Weather Label: Light Rain/Snow + Heavy Rain/Snow together | Group | hour | Handle rare category 4 (DQ-04) | 3 groups | Built. Use only with hour-table measures. |
| C15 | Top 10 Days Set | Set on `Dteday (Day.Csv)`: top 10 by `SUM(Cnt (Day.Csv))` | Set | day | Highlight peak demand days | 10 members, all in 2012; highest is 2012-09-15 | Built (shown as shapes on the scatter) |
| C16 | Weather Label (Day) | Same `CASE` as C05, using the **day** table's `weathersit` | Row-level (string) | day | Weather label for daily charts (hourly and daily weather values differ) | Clear 463 days, Mist/Cloudy 247, Light Rain/Snow 21, no Heavy | Built and checked |
| C17 | Temp °C (Day) | `[Temp (Day.Csv)] * 41` | Row-level (numeric) | day | Real daily temperature for daily charts | Min about 2.4, max about 35.3, average about 20.3 | Built and checked |
| C18 | YoY Growth % (LOOKUP) | `(SUM([cnt]) - LOOKUP(SUM([cnt]), -1)) / LOOKUP(SUM([cnt]), -1)` | Table calculation | hour or day (same totals) | Year-on-year growth. Computed along Year Label (Table Down), with 2011 hidden, not filtered. | 2011 Null, 2012 +64.9% | Built (KPI matched) |
| C19 | Temp Bin (Day) | Bins of `Temp °C (Day)`, size 5 | Bin | day | Temperature ranges for daily charts | Averages by bin: 5 about 1,695, 10 about 3,264, 15 about 4,192, 20 about 5,577, 25 about 5,726, 30 about 5,418 | To confirm whether built |
| C20 | Year Label (Day) | `IF [Yr (Day.Csv)] = 0 THEN "2011" ELSE "2012" END` | Row-level (logical) | day | Discrete year label for daily charts, so trend lines split by year | Two legend entries | Built and checked |
| C21 | Cnt (Day.Csv) (bin) | Bins of daily `cnt`, size 500 | Bin | day | Histogram of daily rentals | Tallest bin 4,500 to 5,000 with 86 days | Built |

## 2. KPI validation

| KPI | Formula / view | Expected | Tableau result | Status |
|---|---|---|---|---|
| Total rentals | `SUM([cnt])` | 3,292,679 | 3,292,679 | Passed |
| 2011 rentals | `SUM([cnt])` by year | 1,243,103 | 1,243,103 | Passed |
| 2012 rentals | `SUM([cnt])` by year | 2,049,576 | 2,049,576 | Passed |
| Average daily rentals | `AVG` of the day table's `cnt` | 4,504 | 4,504 | Passed |
| YoY growth | C18 | +64.9% | +64.9% | Passed |
| Casual share | C11 | 18.8% | 18.8% | Passed |

## 3. Row-level versus aggregate comparison

| Measure | Calculation | Tableau result | CSV check | Why it differs |
|---|---|---|---|---|
| Casual share, aggregate | C11 `SUM(casual) / SUM(cnt)` | 18.8% | 18.8% | Weights every rental equally |
| Casual share, row-level average | `AVG(C12)` | *To fill* | about 17.2% | Weights every hour equally, so low-volume hours (such as 3am) count as much as busy ones |

## 4. Cross-checks for the exploratory views

*Expected values come from the CSV files. Fill in the "Tableau result" column once confirmed.*

| View | Expected value | Tableau result |
|---|---|---|
| Average daily rentals, Winter / Spring / Summer / Fall | about 2,604 / 4,992 / 5,644 / 4,728 | |
| Average daily rentals, Clear / Mist-Cloudy / Light Rain-Snow | about 4,877 / 4,036 / 1,803 | |
| Heatmap: busiest cell | Tuesday 5pm, about 544 rentals per hour | |
| Heatmap: weekend peak | about 1pm (Saturday about 385, Sunday about 375) | |
| Scatter: marks | 731 (one dot per day) | 731 marks, two trend lines |
| Scatter: R-squared by year | about 0.59 (2011) and 0.50 (2012) | |
| Histogram: tallest bin | 4,500 to 5,000 with 86 days | |
| Dual axis: highest / lowest month | Sep 2012 about 218,573 / Jan 2011 about 38,189 | |
| Dual axis: temperature | peak about 31 °C (Jul 2011), low about 8 °C (Jan 2011) | |
| Casual share by temperature bin | 0: 4.0%, 5: 6.1%, 10: 10.7%, 15: 16.0%, 20: 19.3%, 25: 21.5%, 30: 24.5%, 35: 25.1% | |
| Average rentals per hour by weather group | Clear about 205, Mist/Cloudy about 175, Rain/Snow about 112 | 3 bars |
| Average daily casual riders, working vs non-working days | about 607 vs 1,371 | |
| Average daily registered riders, working vs non-working days | about 3,978 vs 2,959 | |
| Lowest day | 2012-10-29, 22 rentals | |

## 5. Advanced calculations (Day 4)

| ID | Name | Formula | Type | Purpose | Test | Status |
|---|---|---|---|---|---|---|
| L01 | | | FIXED LOD | | | |
| L02 | | | INCLUDE LOD | | | |
| L03 | | | EXCLUDE LOD | | | |
| P01 | | | Parameter | | | |
| T01 | | | Table calculation | | | |

## 6. Design decisions

| Decision | Reason |
|---|---|
| Daily charts use day-table fields, and hourly charts use hour-table fields | Hourly and daily weather and temperature values differ (daily temperature 2.4 to 35.3 °C, hourly 0.8 to 41 °C, and the daily file has no weather category 4) |
| C10 uses hours 7–9 and 16–19 | `hr` is the start of the hour. The BRD wording will be changed to match. |
| Casual-share chart excludes the 40 °C bin | Only 2 hours of data in that bin |
| Season labels follow the dates, not the readme | See DQ-12 |
| C18 uses LOOKUP, with 2011 hidden and not filtered | A filter would remove 2011 before the table calculation runs and give Null for 2012 |
| Season bar average line | Tableau's average line is the average of the four bars (about 4,492), not the overall daily average (4,504). On Day 4 a FIXED LOD can give the exact figure. |

## 7. Calculation issues found and fixed

| ID | Field / view | Problem | Cause | Fix |
|---|---|---|---|---|
| CI-01 | C02 Season Label | The readme labels did not match the dates | Season codes follow astronomical seasons (1 = winter), not the readme | Relabelled by date (DQ-12) |
| CI-02 | Heatmap | `hr` aggregated as `SUM(hr)` | Integer fields import as measures | Converted `hr` to a dimension |
| CI-03 | Scatter | Only one dot | Measures were aggregated across all days | Added `dteday` (Exact Date) to Detail |
| CI-04 | Scatter | One trend line instead of one per year | Year was a continuous number on Color | Created discrete `Year Label (Day)` (C20) and enabled trend line per colour |
| CI-05 | Dual-axis chart | Temperature showed 964.1 for July 2011 | Temperature was summed (31 days × 31.1 °C) | Changed the aggregation to Average |
| CI-06 | C18 LOOKUP | "Computed along Table (Across)" and Null results | Compute Using direction did not match the layout | Set Compute Using to Table (Down) / Year Label |
| CI-07 | Daily charts | Hourly weather and temperature mixed with daily measures | The two tables describe different things | Created C16 and C17 from the day table |
| CI-08 | Casual vs registered by temperature | Chart showed totals, not shares, in two panels with different scales | Raw `SUM` measures | Replaced with C11 (Casual Share %) by temperature bin |
