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

## 5. Advanced calculations (Days 4 to 6)

*Status "Built" means you reported creating it. Fill the "Tableau result" column from your own tests.*

### 5.1 LOD expressions

| ID | Name | Formula | Type | Purpose | Expected value | Tableau result | Status |
|---|---|---|---|---|---|---|---|
| L01 | Daily Total (FIXED) | `{ FIXED [dteday] : SUM([cnt]) }` | FIXED | Show the daily total on hourly rows | 2012-09-15 = 8,714 · 2012-10-29 = 22 | To fill | Built |
| L02 | Avg Daily Rentals (FIXED) | `AVG({ FIXED [dteday] : SUM([cnt]) })` | FIXED | Average rentals per day from the hour table | Winter / Spring / Summer / Fall = 2,604 / 4,992 / 5,644 / 4,728. Plain `AVG(cnt)` gives about 190 (per hour). | To fill | Built |
| L03 | Peak Share per Day (FIXED) | `{ FIXED [dteday] : SUM(IF [Peak Hour Flag] THEN [cnt] END) } / { FIXED [dteday] : SUM([cnt]) }` | FIXED | Share of each day's rentals in peak hours | 2011-01-01 = 26.1%. Average over all days about 50.4%. | To fill | Built |
| L04 | Share of Grand Total (FIXED) | `SUM([cnt]) / SUM({ FIXED : SUM([cnt]) })` | FIXED | Show filter order of operations | No filter 37.8% / 62.2%. Year = 2012 with a normal filter: 62.2%. As a context filter: 100%. | Matched all three stages (reported) | Built and checked |
| L05 | Avg Daily Rentals (INCLUDE) | `AVG({ INCLUDE [dteday] : SUM([cnt]) })` | INCLUDE | Cross-check of L02 | Same four values as L02 | To fill | Built |
| L06 | Share of Weekday Total (EXCLUDE) | `SUM([cnt]) / MIN({ EXCLUDE [hr] : SUM([cnt]) })` | EXCLUDE | Each hour's share of its weekday total | Tuesday 5pm = 12.1% · Saturday 1pm = 8.5% | To fill | Built |

### 5.2 Parameters and parameter-driven fields

| ID | Name | Definition | Purpose | Expected value | Tableau result | Status |
|---|---|---|---|---|---|---|
| P01 | Metric Selector | String list: Total, Casual, Registered. Default Total. | Switch the metric on page 2 | Total 3,292,679 · Casual 620,017 · Registered 2,672,662 | Casual and Registered worked (reported) | Built and checked |
| P01a | Selected Metric (Avg per Hour) | `CASE [Metric Selector] WHEN "Total" THEN AVG([cnt]) WHEN "Casual" THEN AVG([casual]) WHEN "Registered" THEN AVG([registered]) END` | Heatmap and hourly profile (hour table) | Busiest heatmap cell: Total 544 · Casual 151 · Registered 489 | To fill | Built |
| P01b | Selected Metric (Daily) | Same `CASE` with `SUM` of the day table's `cnt`, `casual` and `registered` | Daily rentals chart (day table) | Average line: Total 4,504 · Casual 848 · Registered 3,656 | Registered 3,656.2 seen | Built and checked |
| P02 | Temperature Threshold | Float, 0 to 35, step 1, default 25 | Threshold analysis on page 3 | See C24 | See C24 | Built |

*The original `Selected Metric` (SUM version) was deleted once P01a and P01b replaced it.*

### 5.3 Table calculations

| ID | Name | Formula / setting | Compute Using | Purpose | Expected value | Tableau result | Status |
|---|---|---|---|---|---|---|---|
| T01 | Running total | Quick Table Calculation, Running Total | Table (Across) | Cumulative monthly rentals | Last month 3,292,679 · Dec 2011 1,243,103 | To fill | Built |
| T02 | Rank | `RANK(SUM([cnt]))` | Table (Across) | Rank months by rentals | Sep 2012 = 1 · Jan 2011 = 24 | To fill | Built |
| T03 | Percent of total | Quick Table Calculation, Percent of Total, by season | Table (Down) | Season share of rentals | Winter 14.3% · Spring 27.9% · Summer 32.2% · Fall 25.6% | Seen in your screenshot: 14.32 / 27.90 / 32.23 / 25.56% (names were wrong at the time, then corrected) | Built and checked |
| T04 | 3-month moving average | `WINDOW_AVG(SUM([cnt]), -2, 0)` | Table (Across) | Smooth monthly rentals | Mar 2011 = 50,150 · Dec 2012 = 158,406 | To fill | Built |
| T05 | Monthly YoY growth | `(SUM([cnt]) - LOOKUP(SUM([cnt]), -12)) / LOOKUP(SUM([cnt]), -12)` | Table (Across) | Growth against the same month last year | Jan 2012 +153.3% · Sep 2012 +71.5% · Dec 2012 +41.7%. First 12 months Null. | To fill | Built |

**Addressing and partitioning:** addressing is the direction a table calculation moves, set by Compute Using. Partitioning is everything else in the view, which restarts the calculation. A running total with Year Label on Rows restarts each year and ends at 1,243,103 for 2011 and 2,049,576 for 2012.

### 5.4 Other fields added on Days 4 to 6

| ID | Name | Formula | Type | Table | Purpose | Status |
|---|---|---|---|---|---|---|
| C22 | Season Label (Day) | `CASE` on the day table's `season`: 1 Winter, 2 Spring, 3 Summer, 4 Fall | Row-level (string) | day | Season label for daily charts | Built and checked (4 bars matched) |
| C23 | Temp Bin Value | `INT([Temp °C] / 5) * 5` | Row-level (numeric) | hour | Plain-number bin, an option as the parameter action source | Optional. Build only if used. |
| C24 | Threshold Group | `IF [Temp °C (Day)] >= [Temperature Threshold] THEN "At or above threshold" ELSE "Below threshold" END` | Row-level (logical) | day | Threshold summary on page 3 | Built. At 25: 242 days / avg 5,632 and 489 / 3,946. At 15: 510 / 5,228 and 221 / 2,833. |

## 6. Design decisions

| Decision | Reason |
|---|---|
| Daily charts use day-table fields, and hourly charts use hour-table fields | Hourly and daily weather and temperature values differ (daily temperature 2.4 to 35.3 °C, hourly 0.8 to 41 °C, and the daily file has no weather category 4) |
| Dashboard filters are Year Label, Season Label and Day Type from the hour table | These do not change within a day, so they are safe on both hourly and daily sheets. The Weather filter was dropped for the same reason as the row above. |
| YoY KPI is excluded from the Year filter | It needs both years, so a year filter would make it Null |
| Metric selector stayed on page 2 | Matches the mockup. Two fields are needed, an average for hourly views and a sum for the daily view. |
| Forecasting and clustering not applied | Only 24 months of data, strong growth and one extreme outlier. Clustering is not needed for any business question. Trend lines are used on the temperature scatter. |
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
| CI-09 | Heatmap | Busiest cell showed 56,605 instead of about 544 | The `SUM` metric field was on the sheet, not the `AVG` one | Used `Selected Metric (Avg per Hour)` |
| CI-10 | Metric selector | Chart showed Null when Casual was selected | Cause not confirmed. The text matched on the `Test Match` check. | Re-checked the field and parameter. Values then appeared. |
| CI-11 | Threshold summary | Clicking the 15 bar gave 730 / 1 days, not 510 / 221 | Cause not confirmed | Parameter action reported working afterwards |

*The full list of problems and their status is in `Issue_Log.md`.*
