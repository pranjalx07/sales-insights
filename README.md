# Sales Insights Dashboard

A Power BI dashboard that summarizes sales performance by customer, product and time. It shows total revenue and sales quantity, ranks customers and products, and tracks revenue trends over time on a star-schema data model.

![Dashboard](screenshots/01-dashboard.png)

## Business Questions

- What are the total revenue and sales quantity?
- Which customers generate the most revenue and sales volume?
- Which products are the top 5 by revenue?
- How does revenue change over time (year, quarter, month and day)?

## Dashboard Contents

| Visual | What it shows |
|---|---|
| KPI cards | Total Revenue and total Sales Quantity |
| Bar chart: Sales Qty by customer | Sales quantity for each customer |
| Bar chart: Revenue by customer | Revenue for each customer |
| Bar chart: Top 5 customers | Five highest-revenue customers |
| Bar chart: Top 5 products | Five highest-revenue products |
| Area chart | Revenue trend over time, with a date hierarchy (year, quarter, month, day) |

## Data Model

The report uses a star schema with a dedicated measures table.

| Table | Type | Purpose |
|---|---|---|
| `sales transactions` | Fact | Individual sales records |
| `sales customers` | Dimension | Customer details |
| `sales products` | Dimension | Product details |
| `sales markets` | Dimension | Market details |
| `sales date` | Dimension | Date table for time analysis |
| `BaseMeasures` | Measures | Revenue and Sales Qty measures |

## Measures

| Measure | Meaning |
|---|---|
| Revenue | Total sales revenue |
| Sales Qty | Total quantity sold |

## Tools Used

- Power BI Desktop
- DAX (measures)
- Data modeling (star schema, relationships)

## How to Open

1. Download `sales_insights_dashboard.pbix` from this repository.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).





## Key Insights

Total revenue stands at 984.81M across 2M in sales quantity.
The top customer (Electricalsara Stores) generates 413.33M—accounting for roughly 42% of total revenue—and also leads volume at around 1M units.
Beyond the top customer, revenue drops steeply to the second-highest (Electricalslytical at 49.64M)..
## Repository Structure

```
sales-insights-dashboard/
├── sales_insights_dashboard.pbix
├── screenshots/
└── README.md
```

## Author

**Pranjal Giri**
Final-year Computer Engineering student, Khwopa College of Engineering (Tribhuvan University)
Email: giripranzal588@gmail.com 
