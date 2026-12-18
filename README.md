# Project 4: Bike Share Demand

## Question

When should a bike share operator add bikes?

## Data

UCI Capital Bikeshare, Washington, DC, 2011 to 2012. The analysis covers 731 days and 17,379 hours.

## Findings

- Clear days averaged 4,877 rentals.
- Misty days averaged 4,036 rentals.
- Light rain or snow days averaged 1,803 rentals, about 63% below clear days.
- At 15 to 25C, clear days averaged 5,435 rentals, compared with 2,040 in rain.
- Working days peaked at 08:00 with 477 rentals per hour and at 17:00 with 525 rentals per hour. Four hours held 38.7% of rentals.
- On non-working days, 11:00 to 15:00 held 41.1% of rentals. Casual riders were 31.7% on non-working days, compared with 13.2% on working days.

## Recommendation

Use two rebalancing plans, one for working days and one for non-working days. Check the forecast before staffing vans. On rain days, use a trigger near one third of clear day demand, while keeping small cover for commute peaks. Move bikes before 07:00 on weekdays, reset before 16:00 for evenings, and move late morning on weekends. Heat above 30C levels off, so do not keep adding bikes only because temperature rises.

## Limits

This is old DC data, not Warsaw today. Demand grew during the period, so levels need local testing before spending money. The file has no station or price data, so it cannot name empty docks or test price effects.

## Portfolio

https://allen2195.github.io
