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
| DQ-02 | Humidity equals zero | 22 hourly rows and 1 daily row, all on 2011-03-10 | A zero humidity is impossible, so it would distort humidity analysis. | Exclude from humidity calculations using `IF [hum] > 0`. Keep rentals. | Planned (Day 3) |
| DQ-03 | Wind speed equals zero | 12.5% of hourly rows | Zeros likely reflect low measurement resolution, not calm weather. | Keep the data. Avoid conclusions about calm days. | Documented |
| DQ-04 | Weather category 4 is rare | 3 hourly rows, 0 daily rows | Too few records for a reliable category. | Keep it, and group with category 3 for display. | Planned (Day 3) |
| DQ-05 | Weather values are normalised | temp, atemp, hum and windspeed are scaled to 0–1 | Raw values mislead readers. | Create real-unit calculated fields (see Data Dictionary). | Planned (Day 3) |
| DQ-06 | Coded categorical fields | season, yr, weathersit, weekday are numeric codes | Unreadable labels on charts. | Create labelled calculated fields. | Planned (Day 3) |
| DQ-07 | Date stored as text | `dteday` imports as text | No date hierarchy or time-series charts. | Change the data type to Date. | To do (Day 2) |
| DQ-08 | Extreme low day | 2012-10-29 has only 22 rentals (Hurricane Sandy) | Appears as an outlier on trend charts. | Keep, and annotate as a known event. | Planned (Day 7) |
| DQ-09 | Join duplication risk | Joining `hour.csv` to `day.csv` repeats each daily value on up to 24 rows. A test join gives 17,379 rows, and summing the daily `cnt` gives 78,791,050 instead of 3,292,679 (about 24 times too high). | Wrong totals if daily and hourly fields are mixed. | Use a relationship (not a join) and never sum daily measures after a join. See `Data_Model.md`. | Documented |
| DQ-10 | Duplicate field names across files | All 16 `day.csv` fields also appear in `hour.csv` | Tableau shows duplicates such as `cnt (day.csv)`, which causes confusion and double counting. | Use only one file's measures in each view. Hide the duplicates from the other table. | To do (Day 2) |
| DQ-11 | Possible zero feels-like temperature | Minimum `atemp` is 0.0, which equals 0 °C | Might be a real reading or a placeholder. Not yet counted. | Check how many rows in Tableau before deciding. | To verify |

## 3. Cleaning decisions summary

- **No rows deleted** and **no values imputed.**
- Zero humidity is excluded only inside humidity calculations.
- Outlier days are kept and annotated, not removed.
- All fixes are done with calculated fields, so the source files stay unchanged.

## 4. Remaining limitations

- No station, location or trip-level data.
- Only two years of history.
- Weather is a coarse category, with no precipitation amounts.
- Data is from 2011–2012 only, so it describes past behaviour.
