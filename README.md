# Tableau Capstone Project: Bike Sharing Demand Analytics

## Project Summary

This project analyses Capital Bikeshare rental data (Washington D.C., 2011–2012) to help a bike-sharing operator understand when, why and by whom bikes are rented. The goal is to support decisions on fleet size, staffing, maintenance and promotions.

It answers six business questions:

1. How many rentals were there, and how fast is demand growing year on year?
2. Which months and seasons have the highest and lowest demand?
3. Which hours and weekdays are busiest, and how do working days differ from non-working days?
4. How strongly do temperature and weather conditions affect rentals?
5. How do casual and registered users differ in when they ride?
6. Which days were unusually low or high, and why?

**Deliverables:** three dashboards (Executive Overview, Demand Patterns, Weather and Riders), a five-point Tableau Story, and the supporting documents in `docs/`.

## Tableau Public Link

*To be added on Day 8. If publishing is not possible, the packaged workbook (.twbx) in `tableau_workbook/` is provided instead.*

## Key Insights

1. **Demand grew strongly.** Rentals rose from 1,243,103 in 2011 to 2,049,576 in 2012 (+64.9%), and every month of 2012 beat the same month of 2011. *Implication:* plan fleet size, docks and staffing for continued growth. The data cannot explain why demand grew.
2. **Seasons and temperature drive demand.** Summer averages about 5,644 rentals a day against about 2,604 in winter (+117%). Demand rises with temperature until about 25 °C, then levels off. *Implication:* schedule maintenance in winter, and have the full fleet ready by spring.
3. **Weekdays are commutes.** Working days peak at 8am and 5–6pm. The seven peak hours carry about 58% of working-day rentals, and about 90% of those rentals are by registered riders. *Implication:* rebalance bikes before rush hours and avoid maintenance then.
4. **Weekends are leisure-led.** Weekend demand peaks around 1pm. Casual riders are 31.9% of weekend rentals against 13.2% on working days, and their share rises with temperature from about 4% to about 25%. *Implication:* promote day passes and membership conversion on warm weekends.
5. **Bad weather cuts demand sharply.** Light rain or snow days average about 1,803 rentals against about 4,877 on clear days (−63%). The lowest day is 2012-10-29 (Hurricane Sandy, 22 rentals). *Implication:* use weather forecasts for staffing and promotions, and plan for service disruption in extreme weather. Only 21 days had rain or snow, so treat the size of the effect as an indication.

## Tableau Features Used

- **Data:** relationship between hourly and daily tables, groups, sets and bins, packaged workbook (Tableau Public stores data as an extract)
- **Calculations:** calculated fields (string, date, logical and numeric), FIXED, INCLUDE and EXCLUDE LOD expressions, parameters (Metric Selector, Temperature Threshold), table calculations (running total, rank, percent of total, moving average, year-on-year with LOOKUP)
- **Analytics:** trend lines (one per year on the temperature scatter), reference lines
- **Dashboards:** KPI cards, containers, filters with set scope, legends, dynamic titles, consistent fonts and colours
- **Interactivity:** highlight action, parameter action, viz-in-tooltip, navigation buttons *(confirm before submitting)*
- **Delivery:** Tableau Story with five points

## Data and Limitations

**Source:** [Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset), UCI Machine Learning Repository, by Hadi Fanaee-T (LIAAD, University of Porto). It is based on Capital Bikeshare logs for 2011–2012, with weather and holiday data added. It contains aggregated counts only and no personal information.

| File | Rows | Grain |
|---|---|---|
| `day.csv` | 731 | One row per day |
| `hour.csv` | 17,379 | One row per hour |

**Preparation:** `dteday` is a Date, coded fields have readable labels, and the normalised weather values are converted back to real units. See `docs/Data_Dictionary.md`, `docs/Data_Model.md` and `docs/Data_Quality_Log.md`.

**Data issues and decisions:**

- **Season labels:** the dataset readme labels season 1 as spring, but the dates show it is winter (21 Dec to 20 Mar). Seasons are labelled by date.
- **Hourly vs daily values:** weather and temperature differ between the hourly and daily files, so daily charts use day-table fields and hourly charts use hour-table fields. There is no weather filter on the dashboards for this reason.
- **Missing hours:** 165 hours have no record and are treated as no recorded rentals.
- **Zero humidity:** 22 values, all on 2011-03-10, are treated as a sensor error and excluded from humidity calculations.
- **Hurricane Sandy:** 2012-10-29 has one recorded hour and 22 rentals. It is kept and annotated.
- **Rare category:** weather category 4 has only 3 hourly rows and no daily rows, so it is grouped with category 3.

**Limitations:**

- There are no station, location or trip-level data.
- Two years of history, from one city.
- Forecasting and clustering were not applied, because 24 months is too short and strong growth and one extreme outlier make a forecast unreliable.
- A join was not run in Tableau. A relationship was used because the tables have different grains.
- The relationship between weather and demand shows association, not cause.

**Known issues:** the filter actions (weather bar to scatter, season bar to monthly line) did not work, and the URL action was not built. See `docs/Issue_Log.md`.

## Repository Contents

```
Tableau-Capstone-Project/
├── data/                 Dataset files (day.csv, hour.csv, readme)
├── docs/                 Requirements (DAD, BRD, FRD), mockups, data dictionary, data model,
│                         data-quality log, calculation register, insights, QA checklist, issue log
├── tableau_workbook/     Draft and final packaged workbooks (.twbx)
├── screenshots/          Dashboard pages, Story points and key interactions
├── README.md
└── .gitignore
```

## Author

Sahana Mansoori P
