# Issue Log

**Project:** Bike Sharing Demand Analytics
**Status key:** Fixed · Open · Resolved (cause not confirmed)

*Add new rows as defects are found. Fill in the "Found by" column (self or peer name).*

| ID | Day found | Area | Description | Cause | Fix | Status |
|---|---|---|---|---|---|---|
| IS-01 | 3 | Season labels | Dataset readme labels seasons 1 = spring to 4 = winter, but the dates show 1 = winter (21 Dec to 20 Mar) | The readme mapping does not match the data | Labelled by date (Winter, Spring, Summer, Fall). Logged as DQ-12. | Fixed |
| IS-02 | 3 | Heatmap | Hour showed as `SUM(hr)` and not as separate columns | Integer fields import as measures | Converted `hr` to a dimension | Fixed |
| IS-03 | 3 | Scatter plot | Only one dot appeared | Measures were aggregated across all days | Added `dteday` (Exact Date) to Detail | Fixed |
| IS-04 | 3 | Scatter plot | One trend line instead of one per year | Year was a continuous number on Color | Created discrete `Year Label (Day)` and enabled trend line per colour | Fixed |
| IS-05 | 3 | Dual-axis chart | Temperature showed 964.1 for July 2011 | Temperature was summed (31 days × 31.1 °C) | Changed the aggregation to Average | Fixed |
| IS-06 | 3 | YoY KPI | "Computed along Table (Across)" message, Null results | Compute Using direction did not match the layout | Set Compute Using to Table (Down) / Year Label | Fixed |
| IS-07 | 3 | Daily charts | Hourly weather and temperature mixed with daily measures | Hour and day tables describe different things (daily weather has no category 4) | Created `Weather Label (Day)` and `Temp °C (Day)` | Fixed |
| IS-08 | 3 | Casual vs registered | Chart showed totals in two panels, not shares | Raw `SUM` measures on separate scales | Replaced with Casual Share % by temperature bin | Fixed |
| IS-09 | 4 | Season charts | Season percent-of-total chart showed correct values under wrong names | Plain `Season` field carried the readme labels | Used `Season Label` / `Season Label (Day)` and rebuilt the season bar | Fixed |
| IS-10 | 5 | Data source | Relationship alert "unknown field dteday" | Data Interpreter was ticked at the time. It is the likely cause but was not confirmed. | Untick Data Interpreter and re-select the relationship fields (confirm what you did) | Confirm status |
| IS-11 | 5 | Heatmap | Busiest cell showed 56,605 instead of about 544 | The `SUM` version of the metric field was on the sheet, not the `AVG` version | Used `Selected Metric (Avg per Hour)` | Fixed |
| IS-12 | 5 | Metric selector | Chart showed Null when Casual was selected | Not confirmed. The parameter text and formula text matched on the `Test Match` check. | Chart showed values after re-checking the field and parameter | Resolved (cause not confirmed) |
| IS-13 | 5 | Page 2 layout | Bottom chart overlapped the hourly profile | Likely a floating object (not confirmed) | Set to tiled and resized | Confirm status |
| IS-14 | 5 | Titles and tabs | "Rendals" typo in KPI titles and axis | Typing error | Renamed sheets and axis titles | Fixed |
| IS-15 | 5 | Formatting | Mixed fonts, truncated legends, leaked field names in axis titles | Default settings | Applied one font, widened legends, renamed axis titles | Fixed |
| IS-16 | 6 | Threshold summary | Clicking the 15 bar gave 730 days / 1 day instead of 510 / 221 | Not confirmed. Replacing the bin field with a plain number field (`Temp Bin Value`) was suggested. | Parameter action later reported working | Resolved (cause not confirmed) |
| IS-17 | 6 | Filter actions | Weather bar → scatter and season bar → monthly line do nothing when clicked | Not found | Not fixed | Open |
| IS-18 | 6 | URL action | Link to the dataset source was not built | Skipped for time | | Open |
| IS-19 | | | | | | |
| IS-20 | | | | | | |

## Notes

- **Join test:** a join of `hour.csv` and `day.csv` was not run in Tableau. A relationship was used because the tables have different grains. The join figures (17,379 rows and a daily `cnt` total of 78,791,050) are calculated from the CSV files, outside Tableau.
- **Forecasting and clustering:** not applied. See the documentation note.
