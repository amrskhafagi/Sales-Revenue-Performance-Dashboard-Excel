# Sales & Revenue Performance Dashboard — Excel

A one-page Excel dashboard for a US retail business. It puts sales, returns, discounts, customers and orders on a single screen, then breaks the totals down by category, city, state, sub-category and sales rep, so the numbers can be read at a glance instead of rebuilt from the raw order table.

## What it answers

- How much sold, how much came back, and what is left: 2,297,201 in total sales, 180,504 in returns, 2,116,697 net.
- What discounting cost: 297,687 in discounts across 5,009 orders from 763 customers.
- Which categories carry the business: Furniture 106,381, Office Supplies 101,889, Technology 99,381.
- Where the revenue sits: New York 55,093, Philadelphia 21,899, Los Angeles 17,898. By state, New York leads at 58,895, then California 48,271 and Texas 32,427.
- Who is selling: West, Anna Andreadi 107,412; Central, Kelly Williams 80,327; East, Chuck Magee 76,833; South, Cassandra Brandow 43,077.
- Which sub-categories matter: Chairs 51,577 and Phones 37,775 lead, Storage 29,487 trails.
- How sales and quantity moved year by year, 2014 to 2017.

## How it is built

Excel only. The order table is the single source; pivot tables produce every cut on the page, slicers filter by city, sales rep and category, and pivot charts (bar, pie, donut, line) are bound to those pivots. Each figure on the dashboard is a pivot output rather than a typed value, so a change in the source table flows through the whole page.

## Data

Four years of US retail order data, 2014 to 2017 on the workbook's Year axis: order date, customer, city, state, region, sales rep, category, sub-category, sales, quantity, discount and whether the order was returned.

## Open it

Open Sales_and_Revenue_Dashboard.xlsx in Excel to see the dashboard page with the pivot tables and charts behind it.

## Files

- Sales_and_Revenue_Dashboard.xlsx, the workbook behind the dashboard: the order table, the pivot tables and the charts on the page.
- sales-dashboard.jpg, the dashboard page as an image.
