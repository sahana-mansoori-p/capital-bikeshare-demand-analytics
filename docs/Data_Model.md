# Data Model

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
| **Extract (chosen)** | Faster, packaged inside the `.twbx`, works offline | Needs a refresh if the data changes. |

**Decision:** use an extract. The data is historical and never changes, and an extract keeps the packaged workbook self-contained.

## 3. Relationship vs join vs blend: test plan

Build all three in Tableau, then record what you see. The "Known value" column comes from checking the files directly.

| Method | How to build | Known / expected value | Your result | Observation |
|---|---|---|---|---|
| Relationship | Drag `hour.csv`, then `day.csv` into the logical layer and relate on `dteday` | Row count stays 17,379 and 731 in each table. Total rentals = 3,292,679. | | |
| Inner join | Join `hour.csv` and `day.csv` on `dteday` in the physical layer | 17,379 rows. Summing the daily `cnt` gives 78,791,050 (about 24 times too high). | | |
| Data blend | Use one file as primary and the other as secondary, linked on `dteday` | Daily totals match when each field is used at date level. | | |

## 4. Validation checks

| # | Check | Expected | Result |
|---|---|---|---|
| 1 | Rows in `hour.csv` | 17,379 | |
| 2 | Rows in `day.csv` | 731 | |
| 3 | Total rentals (hour `cnt`) | 3,292,679 | |
| 4 | Total rentals (day `cnt`) | 3,292,679 | |
| 5 | 2011 total | 1,243,103 | |
| 6 | 2012 total | 2,049,576 | |
| 7 | Distinct dates | 731 | |
| 8 | Date range | 2011-01-01 to 2012-12-31 | |
| 9 | Nulls in any field | 0 | |
| 10 | Join row count | 17,379 | |

## 5. When to use each method

| Method | Use when | Risk |
|---|---|---|
| **Relationship** | Tables have different grains (daily and hourly). This is the recommended approach here. | Always check totals when fields from both tables are in one view. |
| **Join** | You need one flat table at a single grain, or the tables share the same grain. | Repeats daily values on every hourly row, which inflates sums. |
| **Blend** | Data comes from separate sources, or you need to aggregate the secondary source to a common level. | The link field must be in the view, and the secondary source is aggregated. |

## 6. Rules for this project

1. Use `hour.csv` measures for hourly analysis and either file for daily totals.
2. Never sum daily measures after joining to hourly rows.
3. Use only one table's copy of each measure in a view. Both files contain `cnt`, `casual` and `registered`.
4. Re-check the totals in section 4 whenever the data source changes.

## 7. Preparation steps completed

*Tick these off in Tableau and add the date.*

- [ ] Connected to `hour.csv` and `day.csv` as text files
- [ ] Changed `dteday` to Date in both tables
- [ ] Created the relationship on `dteday`
- [ ] Tested a join and a blend
- [ ] Created an extract
- [ ] Ran the validation checks in section 4
- [ ] Saved the workbook as `Bike_Sharing_Draft.twbx`
