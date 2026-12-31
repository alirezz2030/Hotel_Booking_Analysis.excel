# Hotel Booking Performance (Excel)

An Excel analysis of 119,390 real hotel bookings: which bookings get canceled, and where room
revenue comes from.

## Business questions

1. How does room revenue change across the year?
2. Which market segments and booking lead times cancel most?
3. Which countries bring the most revenue?

## Key findings (both hotels)

| Finding | Value |
|---|---|
| Cancellation rate, including no-shows | 37.0% |
| Cancel rate, booked 0-7 days ahead | 9.6% |
| Cancel rate, booked 366+ days ahead | 67.7% |
| Cancel rate, group bookings | 61.1% |
| Cancel rate, direct bookings | 15.3% |
| Estimated room revenue | 25,996,324 |
| Average daily rate (ADR) | 103.05 |

**Possible actions to test:** ask for deposits or reconfirmation on long-lead and group bookings,
and encourage direct booking. These are associations in past data, not proof of cause.

## How to use

Open `Hotel_Booking_Analysis.xlsx` and choose **All**, **City Hotel** or **Resort Hotel** in the
yellow cell (`Dashboard!B4`). KPIs, summaries and charts update.

## Sheets

| Sheet | Content |
|---|---|
| Dashboard | Hotel filter, five KPIs, four charts |
| Monthly | Metrics by arrival month |
| Segments | Metrics by market segment |
| Lead Time | Metrics by days between booking and arrival |
| Countries | Top 10 countries by bookings |
| Data | One row per booking |
| Notes | Source and assumptions |

## Skills shown

`COUNTIFS`, `SUMIFS`, `AVERAGEIFS`, a drop-down filter with data validation, an Excel table,
charts and data preparation.

## Method and limits

- Room revenue = ADR x nights, for bookings not canceled, with ADR above 0 and below 1,000.
  It is an estimate, not accounting revenue.
- The source file gives no currency and no booking ID. Identical-looking rows were kept.
- Month, lead band, guests, revenue and nights sold were prepared in Python and stored as values.
  Summary sheets use live formulas.
- Arrivals run from July 2015 to August 2017, so yearly totals are not comparable.
- The data covers two hotels in Portugal and may not apply elsewhere.

## Data source

Antonio, N., de Almeida, A. and Nunes, L. (2019).
[Hotel booking demand datasets](https://www.sciencedirect.com/science/article/pii/S2352340918315191).
*Data in Brief*, 22, 41-49. Copy used:
[TidyTuesday, 2020-02-11](https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11).
