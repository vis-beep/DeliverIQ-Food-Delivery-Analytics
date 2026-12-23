# DeliverIQ: Food Delivery Operations Intelligence

An analysis of food delivery operations using **Power BI** for data preparation and reporting, and **Tableau** for interactive visualisation. It examines what affects delivery time, cancellations, customer ratings and revenue.

| Orders | Customers | Restaurants | Period |
|:---:|:---:|:---:|:---:|
| 50,000 | 5,000 | 800 | Jan–Dec 2024 |

## Problem Statement

Order, customer and restaurant data sit in separate files and cannot be analysed together in raw form. This project cleans and links them, then presents the results in dashboards that help operations managers improve delivery performance.

## Tools

- **Power BI Desktop:** Power Query for cleaning, data modelling and report pages
- **Tableau:** calculated fields, worksheets and dashboards

## Workflow

1. Import the orders, customers and restaurants CSV files.
2. Profile data quality and set data types.
3. Retain cancelled orders, keeping their delivery fields as null rather than zero.
4. Derive columns: cancellation flag, net order value, promo used, order month, hour band and distance band.
5. Build many-to-one relationships on `customer_id` and `restaurant_id`.
6. Build the Power BI report pages and Tableau dashboards.

## Dashboards

**Power BI**
- **Operation View:** headline KPIs, order trends, hourly demand and weekday vs weekend delivery time
- **Delivery Performance & Cancellations:** effects of traffic, weather and distance

**Tableau**
- **Operations Overview:** KPIs, monthly trend and orders by hour
- **Delivery Performance and Cancellations:** delivery time, ratings and cancellations
- **Restaurants, Customers and Promotions:** cuisines, zones, restaurant map, loyalty tiers and promo codes

## Key Results

| Metric | Value |
|---|---|
| Cancellation rate | 6.07% |
| Average delivery time | 41.3 minutes |
| Average delivery rating | 2.97 / 5 |

Delivery time and rating cover delivered orders only.

## Key Insights

- **Distance matters most.** Orders under 2 km average 29.5 minutes; orders of 8 km and above average 71.8 minutes, with a rating of 1.64.
- **Meal-time peaks are slower.** Hours 12–14 and 19–22 hold 59.1% of orders and average 44.9 minutes, against 36.1 minutes at other times.
- **Rain hurts service.** It adds about 8.8 minutes and lowers the average rating from 3.11 to 2.34.
- **Preparation time matters.** Orders from restaurants taking 8–12 minutes to prepare average 30.2 minutes for delivery, against 53.7 minutes for those taking 29–36 minutes.
- **Zones differ.** Koramangala averages 36.2 minutes, while Yelahanka averages 51.1 minutes.
- **Cancellations stay flat.** They remain near 6% across traffic, weather, day type and loyalty tier.

## Recommendations

- Review long-distance delivery limits and show realistic time estimates.
- Schedule more drivers during lunch and dinner peaks and during rain.
- Work with slow-preparing restaurants and increase driver supply in slow zones.
- Evaluate the cost of promo codes against the extra orders they bring.

## Repository Structure

```
DeliverIQ/
├── README.md
├── data/
│   ├── order_data.csv
│   ├── customers_clean_dataset.csv
│   └── restaurant_clean_dataset.csv
├── powerbi/
│   └── POWER_BI_PROJECT.pbix
├── tableau/
│   ├── Operations_Overview.twb            (to be added)
│   ├── Delivery_Performance.twb
│   └── Restaurants_Customers_Promotions.twb
└── report/
    └── DeliverIQ_Report.pdf
```

## How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Open the `.twb` files in Tableau. If prompted, locate the data files. A `.twb` file does not contain the data.

## Limitations

- There is no promised delivery time, so on-time and late-delivery rates cannot be measured.
- The currency of monetary fields is not stated.
- Cancellation reasons are not recorded.
- The findings show associations, not cause and effect.

## Author

**Vishnu Badiger** (USN: ENG25DS0147)
CSE (Data Science), Section DS C (C2)
Dayananda Sagar University
