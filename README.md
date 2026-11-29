# Cyclistic-case-study
Google Data Analytics capstone: how annual members and casual riders use Cyclistic bikes differently

## Business Task
Cyclistic is a bike-share company in Chicago that offers single-ride passes, full-day passes, and annual memberships. Customers who purchase single-ride or full-day passes are classified as casual riders, while customers with annual memberships are classified as members. Cyclistic’s finance analysts have determined that annual members are more profitable than casual riders, so the company aims to increase its membership base.

The business task is to analyze how casual riders and annual members use Cyclistic bikes differently by comparing the number of rides, ride duration, day-of-week patterns, and monthly usage patterns using trip data from Q1 2019 and Q1 2020.

The findings will help Lily Moreno, Director of Marketing, and the Cyclistic executive team develop data-driven marketing strategies to convert casual riders into annual members.

## Data Source

- **Data:** Divvy bike-share trip data from Chicago (used as Cyclistic data for this case study), downloaded from the [Divvy trip data page](https://divvy-tripdata.s3.amazonaws.com/index.html).
- **Files used:** `Divvy_Trips_2019_Q1` (365,069 rides) and `Divvy_Trips_2020_Q1` (426,887 rides).
- **License:** Made publicly available by Motivate International Inc. under the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement).
- **Privacy:** The data contains no personal information about riders, so individual riders cannot be identified or tracked across rides.
- **Credibility (ROCCC):** The data is original first-party data from the bike-share operator, comprehensive for the period covered, and properly cited. Its main weaknesses are that it covers only winter months (January–March) and is several years old.

## Process

**Tools**
- **Google Sheets** – cleaning and analysis of each quarter separately
- **Microsoft Excel** – merging both quarters and combined analysis with PivotTables
- **Tableau Public** – visualizations
- **GitHub** – documentation

**Cleaning and preparation** (full details in [CHANGELOG.md](CHANGELOG.md))
1. Renamed the 2019 columns to match the 2020 naming and changed rider types from "Subscriber / Customer" to "member / casual".
2. Removed columns that only existed in one year (e.g. gender, birthyear, latitude/longitude) so both years could be compared.
3. Removed 3,768 rides from "HQ QR" in 2020 (company test and maintenance trips, not customer rides).
4. Removed 3,908 rides shorter than 60 seconds in 2020, to match the 2019 data, where trips under 60 seconds are not included.
5. Added calculated columns: `ride_length`, `day_of_week`, `month` and `year`.
6. Checked for duplicates, blanks and negative ride lengths (none remaining).

**Final dataset:** 784,280 rides (365,069 from Q1 2019 and 419,211 from Q1 2020).

**Analysis**
- Descriptive statistics for each year: mean, median, minimum and maximum ride length, and the most common day of the week.
- PivotTables comparing members and casual riders by ride length, day of the week and month.
- Used the **median** rather than the mean to describe a typical ride, because a few extremely long rides (up to about 123 days) pull the average up.
- Verified that the combined Excel results matched the per-year Google Sheets results exactly.

## Key Findings

1. **Casual riders take much longer rides.** The median casual ride lasted about
   23 minutes in both Q1 2019 and Q1 2020, compared with about 8–9 minutes for
   members — nearly three times as long. Averages are much higher because of a
   small number of extremely long rides (mostly casual), so medians are used to
   describe a typical ride.

2. **Members ride on weekdays; casual riders ride on weekends.** About 83–84% of
   member rides happen Monday–Friday, peaking midweek, which is consistent with
   commuting. In contrast, 42% (2019) and 50% (2020) of casual rides happen on
   Saturday or Sunday.

3. **Casual riding rises sharply with warmer weather.** In both years, casual
   rides grew fastest from February to March. Casual riders made up 9.6% of rides
   in March 2019 and 17.6% in March 2020.

4. **The casual segment is growing.** Casual riders accounted for 6.3% of Q1 rides
   in 2019 and 10.6% in 2020 (23,163 → 44,525 rides).

### Limitations
- The data covers January–March only (winter), so it does not show summer patterns.
- There are no rider IDs, so the analysis counts rides, not individual riders,
  and cannot measure how often a person rides.
- March 2020 was likely affected by the start of COVID-19: member rides fell 9%
  from February to March 2020, compared with a 60% rise in the same period of 2019.

## Visualizations

<img src="chart1_ride_length.png" alt="Median ride length: casual vs member" width="650">

**Interactive chart:** [Rides by day of the week – Tableau Public](public.tableau.com/app/profile/kenneth.michael.kalu)

** (https://public.tableau.com/app/profile/kenneth.michael.kalu/vizzes)

## Recommendations

1. **Focus marketing on weekends.** Casual riders take 42–50% of their rides on
   Saturday and Sunday. Weekend promotions, in-app messages and on-site campaigns
   at busy weekend stations would reach them when they are actually riding.

2. **Show casual riders the value of membership for longer rides.** A typical
   casual ride lasts about 23 minutes, nearly three times longer than a member
   ride. Messaging that compares what a casual rider pays per ride with the cost
   of a membership could make the savings concrete.

3. **Launch the campaign in early spring.** Casual riding grows sharply as the
   weather warms (casual riders made up 17.6% of rides in March 2020). Starting
   the campaign in March or April reaches casual riders before the summer peak.

