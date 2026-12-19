# Data-Quality Log

**Dataset:** Bike Sharing Dataset (`day.csv`, `hour.csv`)
**Checks run:** null and duplicate scan, range checks, cross-file reconciliation, date completeness

## 1. Checks that passed

| Check | Result |
|---|---|
| Null values | None in either file |
| Duplicate rows | None in either file |
| `casual + registered = cnt` | Holds on every row |
| Hourly totals vs daily totals | Match exactly for all 731 days |
| Annual totals | 2011 = 1,243,103; 2012 = 2,049,576; combined = 3,292,679 |
| Date coverage | 731 days, 2011-01-01 to 2012-12-31, no day absent from `hour.csv` |
| Column consistency | Every `day.csv` field also appears in `hour.csv`, which adds only `hr` |
| Weekday coding | Confirmed 0 = Sunday |

## 2. Issues found

| ID | Issue | Evidence | Impact | Decision | Status |
|---|---|---|---|---|---|
| DQ-01 | Missing hourly records | 17,379 rows vs 17,544 possible hours (165 missing). 655 days have all 24 hours and 76 days have fewer. Gaps are mostly overnight hours (2–5am) and cluster in January 2011 (56) and October 2012 (36). | Averages by hour could be overstated, because empty hours are absent instead of zero. | Treat as no rentals recorded. Do not insert rows. Mention in tooltips or notes where hourly averages are shown. | Documented |
| DQ-02 | Humidity equals zero | 22 hourly rows and 1 daily row, all on 2011-03-10 | A zero humidity is impossible, so it would distort humidity analysis. | Exclude from humidity calculations using `IF [hum] > 0`. Keep rentals. | Handled (C09 `Humidity %`). Confirm 22 nulls. |
| DQ-03 | Wind speed equals zero | 12.5% of hourly rows | Zeros likely reflect low measurement resolution, not calm weather. | Keep the data. Avoid conclusions about calm days. | Documented |
| DQ-04 | Weather category 4 is rare | 3 hourly rows, 0 daily rows | Too few records for a reliable category. | Keep it, and group with category 3 for display. | Handled (C14 group) |
| DQ-05 | Weather values are normalised | temp, atemp, hum and windspeed are scaled to 0–1 | Raw values mislead readers. | Create real-unit calculated fields (see Data Dictionary). | Handled (C06 to C08, C17) |
| DQ-06 | Coded categorical fields | season, yr, weathersit, weekday are numeric codes | Unreadable labels on charts. | Create labelled calculated fields. | Handled (C01 to C05, C16, C20, C22) |
| DQ-07 | Date stored as text | `dteday` imports as text | No date hierarchy or time-series charts. | Change the data type to Date. | To confirm in Tableau (it may have been detected automatically) |
| DQ-08 | Extreme low day | 2012-10-29 has only 22 rentals (Hurricane Sandy) | Appears as an outlier on trend charts. | Keep, and annotate as a known event. | Handled (annotated on the daily rentals chart, page 2) |
| DQ-09 | Join duplication risk | Joining `hour.csv` to `day.csv` repeats each daily value on up to 24 rows. A test join gives 17,379 rows, and summing the daily `cnt` gives 78,791,050 instead of 3,292,679 (about 24 times too high). | Wrong totals if daily and hourly fields are mixed. | Use a relationship (not a join) and never sum daily measures after a join. The figures here are calculated from the CSV files, outside Tableau, because the join test was not performed in Tableau. See `Data_Model.md`. | Documented |
| DQ-10 | Duplicate field names across files | All 16 `day.csv` fields also appear in `hour.csv` | Tableau shows duplicates such as `cnt (day.csv)`, which causes confusion and double counting. | Use only one file's measures in each view. Hide the duplicates from the other table. | Ongoing (apply in every view) |
| DQ-11 | Possible zero feels-like temperature | Minimum `atemp` is 0.0, which equals 0 °C | Might be a real reading or a placeholder. Not yet counted. | Check how many rows in Tableau before deciding. | To verify |
| DQ-12 | Season codes do not match the readme labels | Season 1 covers 1 Jan to 20 Mar and 21 to 31 Dec, season 2 starts 21 Mar, season 3 starts 21 Jun, season 4 starts 23 Sep. These are astronomical seasons, so 1 = winter, 2 = spring, 3 = summer, 4 = fall. The readme says 1 = spring, 2 = summer, 3 = fall, 4 = winter. | Using the readme labels would call the coldest, lowest-demand season "Spring" and put every season one step out. | Label by date: 1 Winter, 2 Spring, 3 Summer, 4 Fall. Note it in the dictionary and README. | Fixed (C02 and C22 label by date) |
| DQ-13 | Hourly and daily weather values differ | Daily temperature runs 2.4 to 35.3 °C against 0.8 to 41 °C hourly. The daily file has no weather category 4, while the hourly file has 3 rows. | Mixing hourly weather with daily measures gives misleading charts. | Daily charts use day-table fields (`Weather Label (Day)`, `Temp °C (Day)`). Hourly charts use hour-table fields. The dashboards have no weather filter. | Handled |
| DQ-14 | Hurricane Sandy day has one recorded hour | 2012-10-29 has a single hourly record (hour 0, 22 rentals). All other hours are absent. | Hourly views show almost nothing for that day. The day is the lowest in the data. | Keep it, annotate it on the daily chart, and mention it in the viz-in-tooltip notes. | Documented |

## 3. Cleaning decisions summary

- **No rows deleted** and **no values imputed.**
- Zero humidity is excluded only inside humidity calculations.
- Outlier days are kept and annotated, not removed.
- All fixes are done with calculated fields, so the source files stay unchanged.
- Daily charts use day-table fields and hourly charts use hour-table fields (DQ-13).

## 4. Remaining limitations

- No station, location or trip-level data.
- Only two years of history.
- Weather is a coarse category, with no precipitation amounts.
- Data is from 2011–2012 only, so it describes past behaviour.
