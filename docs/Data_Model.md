# Data Model

*Status: updated after Day 7. Cells marked "To fill" must be entered from your own Tableau checks.*

## 1. Sources

| Table | File | Rows | Grain | Role |
|---|---|---|---|---|
| hour | `hour.csv` | 17,379 | One hour | Primary table. Used for time-of-day analysis. |
| day | `day.csv` | 731 | One day | Daily KPIs and trends. |

**Key:** `dteday` (each day has up to 24 hour rows, so the relationship is one day to many hours).
`instant` is not a key, because it is just a row counter that differs between the files.

## 2. Connection type

| Option | Pros | Cons |
|---|---|---|
| Live | Always reflects the file | Slower with text files. No benefit here, because the data is static. |
| **Extract** | Faster, packaged inside the `.twbx`, works offline | Needs a refresh if the data changes. |

**Decision:** Tableau Public stores data as an extract by default, so a live connection isn't available. This suits the project, because the data is static and the workbook stays self-contained.

## 3. Relationship vs join vs blend

| Method | How it was built | Known / expected value | Your result | Observation |
|---|---|---|---|---|
| Relationship | `day.csv` related to `hour.csv` on `dteday`, one-to-many (day to hour), in the logical layer | Row count stays 17,379 and 731 in each table. Total rentals = 3,292,679. | *To fill* | Chosen for the dashboards because the tables have different grains. |
| Inner join | **Not performed in Tableau.** | Calculated from the CSV files, outside Tableau: a join on `dteday` gives 17,379 rows, and summing the daily `cnt` gives 78,791,050 instead of 3,292,679, because each daily value repeats on up to 24 hourly rows. | Not tested | A relationship avoids this duplication. The join figures are calculated, not tested in Tableau. |
| Data blend | Two separate data sources linked on `dteday` | Daily totals match when each field is used at date level. | *To fill* | *To fill* |

## 4. Validation checks

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | Rows in `hour.csv` | 17,379 | *To fill* |
| 2 | Rows in `day.csv` | 731 | *To fill* |
| 3 | Total rentals (hour `cnt`) | 3,292,679 | *To fill* |
| 4 | Total rentals (day `cnt`) | 3,292,679 | *To fill* |
| 5 | 2011 total | 1,243,103 | *To fill* |
| 6 | 2012 total | 2,049,576 | *To fill* |
| 7 | Distinct dates | 731 | *To fill* |
| 8 | Date range | 2011-01-01 to 2012-12-31 | *To fill* |
| 9 | Nulls in any field | 0 | *To fill* |
| 10 | Join row count | 17,379 | Not applicable (join not performed in Tableau) |

## 5. When to use each method

| Method | Use when | Risk |
|---|---|---|
| **Relationship** | Tables have different grains (daily and hourly). This is the recommended approach here. | Always check totals when fields from both tables are in one view. |
| **Join** | You need one flat table at a single grain, or the tables share the same grain. | Repeats daily values on every hourly row, which inflates sums. |
| **Blend** | Data comes from separate sources, or you need to aggregate the secondary source to a common level. | The link field must be in the view, and the secondary source is aggregated. |

## 6. Rules for this project

1. Use hour-table fields for hourly charts and day-table fields for daily charts. Do not mix hourly and daily weather or temperature fields in one view (see section 8).
2. Never sum daily measures after joining to hourly rows.
3. Use only one table's copy of each measure in a view. Both files contain `cnt`, `casual` and `registered`.
4. Re-check the totals in section 4 whenever the data source changes.

## 7. Preparation steps

- [x] Connected to `hour.csv` and `day.csv` as text files
- [x] Created the relationship on `dteday` (one-to-many, day to hour)
- [x] Saved the workbook as a packaged `.twbx` in `tableau_workbook/`
- [ ] Confirmed `dteday` is a Date in both tables
- [ ] Tested a blend
- [ ] Ran the validation checks in section 4
- [~] Join test: not performed in Tableau (see section 3)
- [~] Extract: not applicable, because Tableau Public stores data as an extract by default

## 8. Modelling notes from the build

| Note | Detail |
|---|---|
| Hourly and daily weather differ | Daily temperature runs about 2.4 to 35.3 °C, hourly about 0.8 to 41 °C, and the daily file has no weather category 4. Daily charts therefore use `Weather Label (Day)`, `Temp °C (Day)`, `Year Label (Day)` and `Season Label (Day)`, built from the day table. See DQ-13. |
| Fields safe on both tables | Year, season, day type and weekday do not change within a day, so the dashboard filters (Year Label, Season Label, Day Type) use the hour-table fields and reach daily sheets as well. |
| Filter scope exception | The YoY KPI compares two years, so it is excluded from the Year filter's scope. |
| Weather filter dropped | A weather filter would mix hourly and daily weather values, so the dashboards have no weather filter. |
| Data Interpreter | Ticking "Cleaned with Data Interpreter" on the data source page broke the relationship ("unknown field dteday"). The CSV files are already clean, so it should stay off. |
| Table-calculation layouts | Monthly table calculations (running total, rank, moving average, YoY) use the hour table's `cnt` on a continuous month axis. |
