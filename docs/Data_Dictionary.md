# Data Dictionary: Bike Sharing Dataset

**Source:** UCI Bike Sharing Dataset (Capital Bikeshare, Washington D.C., 2011–2012)
**Files:** `day.csv` (731 rows, one row per day) and `hour.csv` (17,379 rows, one row per hour)
**Shared key:** `dteday`

## 1. Source fields

All fields in `day.csv` also exist in `hour.csv`. `hour.csv` has one extra field, `hr`.

| Field | In day.csv | In hour.csv | Source type | Tableau type | Description | Values / range | Notes |
|---|---|---|---|---|---|---|---|
| instant | Yes | Yes | Integer | Number (whole) | Record index | 1–731 (day), 1–17,379 (hour) | Row counter only. Not a key, and not comparable between files. |
| dteday | Yes | Yes | Text | **Date** | Calendar date | 2011-01-01 to 2012-12-31 | Change to Date. Join key between files. |
| season | Yes | Yes | Integer | Number (whole) | Season | 1 winter, 2 spring, 3 summer, 4 fall (by date, see DQ-12) | The original readme labels these 1 spring to 4 winter, but the dates show 1 = Dec 21 to Mar 20. Create a labelled field. |
| yr | Yes | Yes | Integer | Number (whole) | Year | 0 = 2011, 1 = 2012 | Create a labelled field. |
| mnth | Yes | Yes | Integer | Number (whole) | Month | 1–12 | |
| hr | No | Yes | Integer | Number (whole) | Hour of day | 0–23 | Hourly file only. |
| holiday | Yes | Yes | Integer | Number (whole) | Public holiday flag | 0 or 1 | 21 holiday days. |
| weekday | Yes | Yes | Integer | Number (whole) | Day of week | 0 = Sunday … 6 = Saturday | Differs from Tableau's own weekday numbering. |
| workingday | Yes | Yes | Integer | Number (whole) | Working-day flag | 1 if not weekend and not holiday | 500 working days. |
| weathersit | Yes | Yes | Integer | Number (whole) | Weather situation | 1 clear, 2 mist/cloudy, 3 light rain/snow, 4 heavy rain/snow | Category 4 is almost absent. |
| temp | Yes | Yes | Decimal | Number (decimal) | Normalised temperature | 0–1 | °C = temp × 41 |
| atemp | Yes | Yes | Decimal | Number (decimal) | Normalised "feels like" temperature | 0–1 | °C = atemp × 50 |
| hum | Yes | Yes | Decimal | Number (decimal) | Normalised humidity | 0–1 | Fraction of 100. See DQ-02. |
| windspeed | Yes | Yes | Decimal | Number (decimal) | Normalised wind speed | 0–1 | Divided by 67. See DQ-03. |
| casual | Yes | Yes | Integer | Number (whole) | Rentals by casual (non-registered) users | ≥ 0 | |
| registered | Yes | Yes | Integer | Number (whole) | Rentals by registered users | ≥ 0 | |
| cnt | Yes | Yes | Integer | Number (whole) | Total rentals | day: 22–8,714; hour: 1–977 | casual + registered |

## 2. Calculated fields built

*Full formulas, tests and status are in `Calculation_Register.md`. Hour-table versions are used for hourly charts and day-table versions for daily charts.*

| Field | Table | Purpose | Formula |
|---|---|---|---|
| Year Label | hour | 2011 / 2012 | `STR(YEAR([dteday]))` |
| Year Label (Day) | day | Discrete year for daily charts | `IF [Yr (Day.Csv)] = 0 THEN "2011" ELSE "2012" END` |
| Season Label | hour | Season name, by date | `CASE [season] WHEN 1 THEN "Winter" WHEN 2 THEN "Spring" WHEN 3 THEN "Summer" WHEN 4 THEN "Fall" END` |
| Season Label (Day) | day | Same, for daily charts | Same `CASE` on the day table's `season` |
| Weekday Name | hour | Day name | `CASE [weekday] WHEN 0 THEN "Sunday" … WHEN 6 THEN "Saturday" END` |
| Day Type | hour | Working / Weekend / Holiday | `IF [holiday]=1 THEN "Holiday" ELSEIF [workingday]=1 THEN "Working Day" ELSE "Weekend" END` |
| Weather Label | hour | Weather name (hourly) | `CASE [weathersit] WHEN 1 THEN "Clear" WHEN 2 THEN "Mist/Cloudy" WHEN 3 THEN "Light Rain/Snow" WHEN 4 THEN "Heavy Rain/Snow" END` |
| Weather Label (Day) | day | Weather name (daily) | Same `CASE` on the day table's `weathersit` |
| Temp °C | hour | Real temperature | `[temp] * 41` |
| Temp °C (Day) | day | Real daily temperature | `[Temp (Day.Csv)] * 41` |
| Feels-Like °C | hour | Real feels-like temperature | `[atemp] * 50` |
| Wind Speed | hour | Real wind speed (unit not stated by the dataset) | `[windspeed] * 67` |
| Humidity % | hour | Real humidity, zeros excluded | `IF [hum] > 0 THEN [hum] * 100 END` |
| Peak Hour Flag | hour | Commute hours (hours 7–9 and 16–19) | `([hr] >= 7 AND [hr] <= 9) OR ([hr] >= 16 AND [hr] <= 19)` |
| Casual Share % | hour | Share of casual riders | `SUM([casual]) / SUM([cnt])` |
| Temp °C (bin) | hour | 5 °C bins | Bin on `Temp °C`, size 5 |
| Weather Label (group) | hour | Light and heavy rain/snow together | Group on `Weather Label` |
| Threshold Group | day | At or above / below the temperature threshold | `IF [Temp °C (Day)] >= [Temperature Threshold] THEN "At or above threshold" ELSE "Below threshold" END` |
| Selected Metric (Avg per Hour) | hour | Parameter-driven hourly average | `CASE [Metric Selector] WHEN "Total" THEN AVG([cnt]) WHEN "Casual" THEN AVG([casual]) WHEN "Registered" THEN AVG([registered]) END` |
| Selected Metric (Daily) | day | Parameter-driven daily total | `CASE [Metric Selector] WHEN "Total" THEN SUM(cnt) WHEN "Casual" THEN SUM(casual) WHEN "Registered" THEN SUM(registered) END` (day-table fields) |
| YoY Growth % (LOOKUP) | hour or day | Year-on-year growth | `(SUM([cnt]) - LOOKUP(SUM([cnt]), -1)) / LOOKUP(SUM([cnt]), -1)` |

**Parameters:** `Metric Selector` (String list: Total, Casual, Registered; default Total) and `Temperature Threshold` (Float, 0 to 35, step 1, default 25).

## 3. Granularity reminder

| Question | Use |
|---|---|
| Hour-of-day patterns | `hour.csv` |
| Daily or monthly totals | Either file. `hour.csv` totals match `day.csv` exactly. |
| Daily fields repeated across hours | Never sum a `day.csv` field after joining it to `hour.csv`. See `Data_Model.md`. |
| Weather or temperature on a daily chart | Use the day-table versions (`Weather Label (Day)`, `Temp °C (Day)`). Hourly and daily values differ (DQ-13). |
