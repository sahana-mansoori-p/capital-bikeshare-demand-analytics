# QA Checklist

**Workbook:** `Bike_Sharing_Draft.twbx` (3 dashboards + Story)
**Tested by:** [Your Name] | **Peer tester:** [Name or role] | **Date:** [date]

**Result key:** **Pass** = checked and matches · **Fail** = does not work · **Open** = known defect, not fixed · **To test** = not yet checked

*Rows marked Pass are ones I could confirm from your dashboard screenshots or your own reports. Re-test anything you are unsure about before you submit.*

## 1. Independent validation (computed in a spreadsheet, not Tableau)

| # | Check | Expected | Spreadsheet value | Dashboard value | Result |
|---|---|---|---|---|---|
| 1.1 | Rows in `hour.csv` | 17,379 | | | To test |
| 1.2 | Rows in `day.csv` | 731 | | | To test |
| 1.3 | Total rentals | 3,292,679 | | 3,292,679 | Pass |
| 1.4 | Rentals in 2011 | 1,243,103 | | | To test |
| 1.5 | Rentals in 2012 | 2,049,576 | | | To test |
| 1.6 | Average rentals per day | 4,504 | | 4,504 | Pass |
| 1.7 | Casual total | 620,017 | | | To test |
| 1.8 | Registered total | 2,672,662 | | | To test |
| 1.9 | Casual share | 18.8% | | 18.8% | Pass |
| 1.10 | YoY growth | +64.9% | | 64.88% (shown) | Pass |
| 1.11 | Highest month | Sep 2012, 218,573 | | | To test |
| 1.12 | Lowest month | Jan 2011, 38,189 | | | To test |
| 1.13 | Zero-humidity rows | 22 (all 2011-03-10) | | | To test |

## 2. Filters

| # | Page | Filter setting | Expected | Result |
|---|---|---|---|---|
| 2.1 | 1 | Year = 2012 | Total 2,049,576 · avg/day 5,600 · casual 18.2% | To test |
| 2.2 | 1 | Year = 2011 | Total 1,243,103 · avg/day 3,406 · casual 19.9% | To test |
| 2.3 | 1 | Season = Summer | Total 1,061,129 · avg/day 5,644 · casual 21.3% | To test |
| 2.4 | 1 | Day Type = Weekend | Total 921,834 · avg/day 4,390 · casual 31.9% | To test |
| 2.5 | 1 | Year = 2012 and Season = Summer | Total 641,479 · avg/day 6,824 · casual 20.4% | To test |
| 2.6 | 1 | Year filter applied | YoY KPI still shows +64.9% (excluded from the year filter's scope) | To test |
| 2.7 | 2 | Year and Season filters | Heatmap, hourly profile and daily chart all respond | To test |
| 2.8 | 3 | Year = 2012 | Weather bar: Clear 6,004 · Mist/Cloudy 4,991 · Light Rain/Snow 2,126 | To test |
| 2.9 | 3 | Season = Summer | Weather bar: Clear 5,878 · Mist/Cloudy 5,222 · Light Rain/Snow 2,752 | To test |
| 2.10 | 3 | Year = 2011 only | No Top 10 stars on the scatter (all top days are in 2012) | To test |
| 2.11 | All | A combination leaving few days (e.g. Light Rain/Snow + Weekend) | No error message or crash | To test |
| 2.12 | 2 | All years | Casual share by day type: Holiday 28.5% · Weekend 31.9% · Working Day 13.2% | Pass |
| 2.13 | 3 | All years | Casual share by temperature: 4.0, 6.1, 10.7, 16.0, 19.3, 21.5, 24.5, 25.1% | Pass |
| 2.14 | 3 | All years | Weather bar: Clear 4,877 · Mist/Cloudy 4,036 · Light Rain/Snow 1,803 | Pass |

## 3. Parameters

| # | Parameter | Setting | Expected | Result |
|---|---|---|---|---|
| 3.1 | Metric Selector | Total | Heatmap busiest cell about 544 · working-day peak about 525 · daily average line 4,504 | To test |
| 3.2 | Metric Selector | Casual | Heatmap busiest cell about 151 · working-day peak about 57 · daily average line 848 | To test |
| 3.3 | Metric Selector | Registered | Heatmap busiest cell about 489 · working-day peak about 468 · daily average line 3,656 | Pass (daily average 3,656.2 seen) |
| 3.4 | Metric Selector | Any | The three chart titles change with the selection | Pass (title showed "Registered") |
| 3.5 | Temperature Threshold | 15 | 510 days at or above (avg 5,228) · 221 below (avg 2,833) | To test |
| 3.6 | Temperature Threshold | 25 | 242 days at or above (avg 5,632) · 489 below (avg 3,946) | To test |
| 3.7 | Temperature Threshold | 30 | 72 days at or above (avg 5,410) · 659 below (avg 4,405) | To test |

## 4. Actions and interactions

| # | Feature | Expected behaviour | Result |
|---|---|---|---|
| 4.1 | Highlight action (page 2): day type bar highlights the hourly profile | The matching line stays bold and the others fade | Pass |
| 4.2 | Parameter action (page 3): click a temperature bar | Threshold summary and its title update to the clicked bar | Pass |
| 4.3 | Viz-in-tooltip (page 2): hover a day in the daily chart | Mini hourly chart appears (2012-09-15: total 8,714, peak at 4pm) | Pass |
| 4.4 | Filter action (page 3): weather bar filters the scatter | Light Rain/Snow shows 21 dots | Open |
| 4.5 | Filter action (page 1): season bar filters the monthly line | Summer shows June to September only | Open |
| 4.6 | URL action: link to the dataset source | Link opens in a new tab | Open (not built) |
| 4.7 | Clearing a selection | Charts return to all values | To test |

## 5. Navigation

| # | Test | Result |
|---|---|---|
| 5.1 | Overview button opens page 1 from each page | To test |
| 5.2 | Demand button opens page 2 from each page | To test |
| 5.3 | Weather button opens page 3 from each page | To test |
| 5.4 | The current page's button is highlighted | To test |
| 5.5 | Story: all five points open, forwards and backwards | To test |

## 6. Null handling and missing data

| # | Test | Expected | Result |
|---|---|---|---|
| 6.1 | Humidity % | 22 nulls, all on 2011-03-10 | To test |
| 6.2 | Monthly YoY growth | First 12 months are Null by design | To test |
| 6.3 | Threshold summary with no days in one group | No error message | To test |
| 6.4 | Missing hours | 165 hours absent. They are treated as no recorded rentals, and the limitation is documented. | To test |
| 6.5 | Day with a single recorded hour | 2012-10-29 shows one hour (22 rentals) in the viz-in-tooltip | To test |

## 7. Formatting and consistency

| # | Test | Result |
|---|---|---|
| 7.1 | No spelling errors in titles, tabs or axes (e.g. "Rendals" corrected to "Rentals") | To test |
| 7.2 | One font family and consistent title sizes across all pages | To test |
| 7.3 | Year colours identical on every page (2011 and 2012) | To test |
| 7.4 | Casual colour identical on every page | To test |
| 7.5 | No cut-off legends, axis titles or labels | To test |
| 7.6 | No leaked field names in axis titles or legends | To test |
| 7.7 | Number formats: thousands separators, 1 decimal on percentages | To test |
| 7.8 | Dashboards named "Executive Overview", "Demand Patterns", "Weather and Riders" | To test |
| 7.9 | No overlapping objects (page 2 bottom charts) | To test |

## 8. Performance

| # | Test | Result |
|---|---|---|
| 8.1 | Each page loads quickly (17,379 rows) | To test |
| 8.2 | Unused sheets and unused calculated fields removed | To test |

## 9. Peer test

**Tester:** [name or role]

| # | Task | Completed? | Notes |
|---|---|---|---|
| 9.1 | Find the busiest hour on a working day | | |
| 9.2 | Find which season has the lowest demand | | |
| 9.3 | Find how rain affects demand | | |
| 9.4 | Switch the metric to casual riders | | |
| 9.5 | Go to the weather page and back | | |

## 10. Summary

| Result | Count |
|---|---|
| Pass | |
| Fail | |
| Open | 3 |
| To test | |

**Known limitations:** no station or trip data, only two years of history, forecasting and clustering not applied, join test not performed in Tableau (relationship used instead).
