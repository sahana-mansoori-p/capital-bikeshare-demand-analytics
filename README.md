[README.md](https://github.com/user-attachments/files/36086713/README.md)

# Tableau Capstone Project: Bike Sharing Demand Analytics

## Project Summary

This project analyses Capital Bikeshare rental data (Washington D.C., 2011–2012) to help a bike-sharing operator understand when, why and by whom bikes are rented. The goal is to support decisions on fleet allocation, staffing and promotions.

The analysis answers six business questions:

1. How many rentals were there, and how fast is demand growing year on year?
2. Which months and seasons have the highest and lowest demand?
3. Which hours and weekdays are busiest, and how do working days differ from non-working days?
4. How strongly do temperature and weather conditions affect rentals?
5. How do casual and registered users differ in when they ride?
6. Which days were unusually low or high, and why?

Three dashboards (Executive Overview, Demand Patterns, Weather & Riders) and a Tableau Story present the findings.

**Status:** work in progress (Day 1 complete: requirements and mockups).

## Tableau Public Link

*To be added on Day 8. If publishing is not possible, the packaged workbook (.twbx) in `tableau_workbook/` is provided instead.*

## Key Insights

*To be completed after validation on Day 7. Each insight will include its business implication.*

- Insight 1 and business implication
- Insight 2 and business implication
- Insight 3 and business implication

## Tableau Features Used

*To be completed as features are built. Planned features:*

- **Data:** relationships, joins, data blending, extracts, groups, sets and bins
- **Calculations:** calculated fields, FIXED / INCLUDE / EXCLUDE LOD expressions, parameters, table calculations
- **Analytics:** reference lines, trend lines, indicative forecast
- **Dashboards:** KPI cards, containers, filters, filter / highlight / parameter / set / URL actions, navigation buttons, dynamic titles, viz-in-tooltip
- **Delivery:** Tableau Story, packaged workbook (.twbx), Tableau Public

## Data and Limitations

**Source:** [Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), UCI Machine Learning Repository, by Hadi Fanaee-T (LIAAD, University of Porto). It is based on Capital Bikeshare system logs for 2011–2012, with weather and holiday data added. The data is aggregated counts only and contains no personal information.

| File | Rows | Grain |
|---|---|---|
| `day.csv` | 731 | One row per day |
| `hour.csv` | 17,379 | One row per hour |

**Preparation (summary):** see `docs/` for the full data dictionary and data-quality log. Main points:

- `dteday` is converted to a Date type.
- Coded fields (season, year, weather, weekday) get readable labels.
- Normalised weather values (temp, atemp, hum, windspeed) are converted back to real units.

**Known data issues:**

- 165 hours are missing from `hour.csv` and are treated as no recorded rentals.
- 22 humidity values equal zero (all on 2011-03-10), treated as a sensor error.
- 12.5% of wind speed values equal zero, likely due to low measurement resolution.
- Weather category 4 (heavy rain/snow) is almost absent (3 hourly rows).
- 2012-10-29 has only 22 rentals (Hurricane Sandy), kept and annotated as a known event.

**Limitations:**

- There are no station or location fields, so maps and station-level analysis are not possible.
- There is no trip duration, origin or destination data.
- Two years of history is short for forecasting, so forecasts are indicative only.
- Data comes from one city and system and is historical (2011–2012).

## Repository Contents

```
Tableau-Capstone-Project/
├── data/                 Dataset files (day.csv, hour.csv, readme)
├── docs/                 Requirements (DAD, BRD, FRD), mockups, data dictionary,
│                         data-quality log, calculation register, QA checklist, issue log
├── tableau_workbook/     Draft and final packaged workbooks (.twbx)
├── screenshots/          Dashboard pages and key interactions
├── README.md
└── .gitignore
```

## Author

Sahana Mansoori P
