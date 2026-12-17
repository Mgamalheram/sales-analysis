# Just in Time — Sales Performance Dashboard

An interactive Power BI sales analytics project built to turn order, shipment, inventory, and fulfillment data into actionable business insights.

## Dashboard sections

1. **Executive Overview** — Gross sales, net sales, profit, profit margin, order volume, average order value, and overall performance trends.
2. **Product Analysis** — Product and category performance, highlighting best sellers, high-profit items, and underperforming products.
3. **Market Analysis** — Sales and profitability comparisons across customer markets and countries.
4. **Category & Department** — Contribution of departments and categories to sales and profit.
5. **Problem Analysis** — Root-cause exploration with a decomposition path: Profit → Market → Country → Department → Category → Product.

## Key business questions

- Which markets and countries contribute most to sales and profit?
- Which products, categories, and departments drive profitability?
- How do sales change over time?
- Where are the main sources of weak or declining profit?
- Which areas should receive more inventory, marketing, or management attention?

## Tools and files

- **Power BI Desktop** — interactive report and data model.
- **Excel** — supporting and cleaned project workbooks.
- **CSV** — orders and shipments, inventory, and fulfillment source data.
- **Project notes** — English presentation notes and an Arabic project explanation.

## Repository structure

The repository is being organized into:
- `PowerBI/` — the editable `.pbix` report.
- `Data/` — source and cleaned datasets/workbooks.
- `Documentation/` — project explanation and presentation notes.
- `Preview/` — exported dashboard pages.

## How to open

Open the Power BI report in **Power BI Desktop**. If the report prompts for data-source paths, update them to the dataset files in the `Data/` folder, then refresh the model.

## Notes

The dashboard's sample overview currently displays approximately 6.15M net sales, 5.52M profit, an 89% profit margin, and 11K orders. These are report snapshot values and may change when the data is refreshed.

---
Created as a portfolio project demonstrating sales performance analysis, product and market insights, and management-focused reporting.
