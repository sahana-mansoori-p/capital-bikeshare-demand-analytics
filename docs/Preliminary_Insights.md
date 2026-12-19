# Insights (updated Day 7)

**Project:** Bike Sharing Demand Analytics (Capital Bikeshare, Washington D.C., 2011–2012)
**Status:** Final for Day 7. These five insights match the Tableau Story captions. Re-check the numbers against the dashboards before submitting.

## Insight 1: Demand grew strongly year on year

- **Finding:** Total rentals rose from 1,243,103 in 2011 to 2,049,576 in 2012 (+64.9%). Every month of 2012 was higher than the same month of 2011, by between about 41% and 157%. Growth was largest in winter, where the average day rose from about 1,667 to 3,531 rentals.
- **Evidence:** KPI sheets, monthly rentals by year, dual-axis chart.
- **Business implication:** Fleet size, docking capacity and staffing need to grow with demand. The data does not explain the cause (no station or membership information), so that needs other data.

## Insight 2: Demand follows the seasons and temperature

- **Finding:** Summer averages about 5,644 rentals a day against about 2,604 in winter (+117%). In the daily scatter plot, rentals rise with temperature up to about 25 °C, then level off. Days of 25–30 °C average about 5,726 rentals and days of 30–35 °C about 5,418.
- **Evidence:** Average daily rentals by season, temperature vs daily rentals scatter plot (trend lines by year), dual-axis chart.
- **Business implication:** Schedule maintenance in winter and bring the fleet to full strength before spring. Very hot days do not bring extra demand.

## Insight 3: Weekday demand is driven by commuting

- **Finding:** On working days, rentals peak at 8am and at 5–6pm. The seven peak hours (7–9 and 16–19) carry about 58% of working-day rentals, and registered riders make up about 90% of the rentals in those hours.
- **Evidence:** Hour × weekday highlight table, Casual Share % filtered by Peak Hour Flag.
- **Business implication:** Rebalance bikes between residential and work areas before the rush hours, and avoid maintenance work during them.

## Insight 4: Weekends are leisure-led, and casual riders respond to warm weather

- **Finding:** Weekend rentals peak around 1pm, and about 49% of non-working-day rentals fall between 11am and 5pm. Casual riders account for about 31.7% of rentals on non-working days against 13.2% on working days. Their share also rises with temperature, from about 4% in the 0–5 °C bin to about 25% in the 30–35 °C bin.
- **Evidence:** Hour × weekday highlight table, casual share by temperature bin.
- **Business implication:** Promote day passes and membership conversion on warm weekends.

## Insight 5: Bad weather cuts demand sharply

- **Finding:** Days with light rain or snow average about 1,803 rentals, against about 4,877 on clear days (−63%). Mist or cloud costs about 17%. The lowest day in the data is 2012-10-29 (Hurricane Sandy), with 22 rentals.
- **Evidence:** Average daily rentals by weather, scatter plot.
- **Business implication:** Use weather forecasts to plan staffing and promotions, and prepare for service disruption in extreme weather.
- **Caution:** Only 21 days had light rain or snow, and no day in the daily data had heavy rain or snow, so treat the size of the effect as an indication, not a precise figure.

## Limitations of these insights

- Based on two years of data from one city.
- No station, location or trip-level data, so no conclusions about where demand occurs.
- Causes of growth are not explained by the data.
- Hourly and daily weather values differ, so daily charts use the day table and hourly charts use the hour table.
