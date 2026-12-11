# Uber Ride Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyzes ride bookings: completed vs cancelled vs incomplete rides, revenue and distance by vehicle type, monthly and quarterly trends, top pickup and drop locations, and customer and driver ratings. A vehicle-type icon slicer filters the whole page.

[imagesdashboard-overview.png](https://github.com/shiri152-commits/Uber-Ride-Analytics-Dashboard-Power-BI-/blob/main/imagesdashboard-overview.png)

## What it shows

- **KPI cards:** completed bookings, lost bookings, revenue, total distance, average distance
- **Booking outcome:** share of completed, cancelled and incomplete rides
- **Trend charts:** completed bookings and revenue by month, with a Month / Quarter toggle
- **Revenue by vehicle type:** Auto, Bike, Go Mini, Go Sedan, Premier Sedan, Uber XL
- **Top pickup and top drop location**
- **Average customer rating and average driver rating**
- **Icon-based slicer:** click a vehicle type to filter every visual on the page

## Data

Public sample dataset of ride bookings (about 150,000 rows) with fields such as date, time, booking ID, booking status, customer ID, vehicle type, pickup and drop location, cancellation reasons, booking value, ride distance, driver and customer ratings, and payment method.

Source: [dataset name and link]

Note on blank values: many fields are blank by design. For example, a ride cancelled by the customer has no booking value, distance or ratings. These blanks were kept as null rather than filled in, so totals only include rides that actually happened.

## Built with

- Power BI Desktop
- Power Query (cleaning, data types, vehicle-type mapping, date handling)
- DAX measures for KPIs, rates and averages
- Icon slicer driven by a small lookup table (vehicle type to icon image URL)

## Credits

Dashboard design and technique are based on the tutorial **"[Tutorial title]"** by **The Developer** ([link]). I rebuilt it by following the video and worked through the data model, measures and formatting myself.


## Disclaimer

This is an independent learning project using a public sample dataset. It is not affiliated with or endorsed by Uber or any other company. Names, logos and icons belong to their respective owners and are used here for practice only.

## How to use

1. Download `Uber_Ride_Analytics_Dashboard.pbix`
2. Open it in Power BI Desktop (Windows). On Mac, use the screenshots or the exported PDF.
3. Click a vehicle-type icon to filter the report.

## Files

- `Uber_Ride_Analytics_Dashboard.pbix`: the report
- `images/`: imagesdashboard-overview.png
- `Uber_Ride_Analytics_Dashboard.pdf`: exported pages (optional)

## About me

Alireza Shiri, accounting and financial analysis. Interested in reconciliation, financial reporting and data analytics (Excel, Power BI, SQL).
