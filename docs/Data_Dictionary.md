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
| season | Yes | Yes | Integer | Number (whole) | Season | 1 spring, 2 summer, 3 fall, 4 winter | Create a labelled field. |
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

## 2. Planned calculated fields

| Field | Purpose | Formula (draft) |
|---|---|---|
| Date | Proper date from text | `DATE([dteday])` (or change the data type) |
| Year Label | 2011 / 2012 | `IF [yr]=0 THEN "2011" ELSE "2012" END` |
| Season Label | Season name | `CASE [season] WHEN 1 THEN "Spring" WHEN 2 THEN "Summer" WHEN 3 THEN "Fall" WHEN 4 THEN "Winter" END` |
| Weekday Name | Day name | `CASE [weekday] WHEN 0 THEN "Sunday" WHEN 1 THEN "Monday" … END` |
| Day Type | Working / Weekend / Holiday | `IF [holiday]=1 THEN "Holiday" ELSEIF [workingday]=1 THEN "Working Day" ELSE "Weekend" END` |
| Weather Label | Weather name | `CASE [weathersit] WHEN 1 THEN "Clear" WHEN 2 THEN "Mist/Cloudy" WHEN 3 THEN "Light Rain/Snow" WHEN 4 THEN "Heavy Rain/Snow" END` |
| Temp °C | Real temperature | `[temp] * 41` |
| Feels-Like °C | Real feels-like temperature | `[atemp] * 50` |
| Humidity % | Real humidity, zeros excluded | `IF [hum] > 0 THEN [hum] * 100 END` |
| Wind Speed | Real wind speed | `[windspeed] * 67` |
| Casual Share % | Share of casual riders | `SUM([casual]) / SUM([cnt])` |
| Peak Hour Flag | Commute hours | `[hr] >= 7 AND [hr] <= 9 OR [hr] >= 16 AND [hr] <= 19` |
| Temperature Bin | 5 °C bins | Bin on `Temp °C`, size 5 |

*Check each formula in Tableau before relying on it, and move the final versions into `Calculation_Register.md` on Day 3.*

## 3. Granularity reminder

| Question | Use |
|---|---|
| Hour-of-day patterns | `hour.csv` |
| Daily or monthly totals | Either file. `hour.csv` totals match `day.csv` exactly. |
| Daily fields repeated across hours | Never sum a `day.csv` field after joining it to `hour.csv`. See `Data_Model.md`. |
