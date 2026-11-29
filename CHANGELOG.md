# Change Log – Cyclistic Case Study

All changes made to the data during cleaning and analysis.
Raw data files were never edited; all changes were made to working copies.

## [29.10.2026] – Setup
- Created repository and project folder structure
- Downloaded Divvy_Trips_2019_Q1 and Divvy_Trips_2020_Q1

- ## [29.10.2026] - Business Statement
Defined business task and project scope (Q1 2019 and Q1 2020 data)

## [29.10.2026] – Data Cleaning: Q1 2019
- Starting row count: 365,069 rides
- Checked for duplicate ride_id: none found
- Renamed columns to match 2020 naming; Subscriber → member, Customer → casual
- Removed bikeid, tripduration, gender, birthyear (not in 2020 data)
- Reordered station columns to match 2020 layout
- Added ride_length, day_of_week, month; converted to values
- Checked: no negative/zero ride_length, no blanks in key columns
- Final row count: 365,069 rides

## [29.10.2026] – Data Cleaning: Q1 2020
- Starting row count: 426,887 rides
- Removed rideable_type, start_lat, start_lng, end_lat, end_lng (not in 2019 data)
- Removed 3,768 rides where start_station_name = "HQ QR" (company test/maintenance trips)
- Added ride_length, day_of_week, month; converted to values
- Removed 3,908 rides under 60 seconds, to match 2019 where such trips are not included
- Final row count: 419,211 rides

- - Verified merge: combined pivot matches per-year results (counts and averages)
- Mean and Medians taken from per-year Google Sheets pivots (Excel PivotTables can't calculate medians)


## [29.10.2026 – Merge (Step 7)
- Exported cleaned Data tabs from Google Sheets as CSV
- Imported both into Excel; appended Q1 2019 below Q1 2020
- Recalculated ride_length, day_of_week, month; added year column
- Combined row count: 784,280 rides (365,069 + 419,211)

- Created chart: median ride length by rider type and year (Excel)
- Created and published Tableau chart: share of rides by day of the week, by rider type and year

