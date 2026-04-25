# Week 1 Dataset: E-Commerce Orders

## File: `ecommerce_orders.csv`

This is the sample dataset used for the Week 1 Data Dashboard build session.

---

## Dataset Overview

| Property | Value |
|----------|-------|
| Rows | 500 |
| Columns | 8 |
| Date Range | 2025-01-01 to 2025-12-31 |
| Format | CSV (comma-separated, UTF-8) |

## Column Definitions

| Column | Type | Description | Example Values |
|--------|------|-------------|----------------|
| `order_id` | Integer | Unique order identifier | 1001, 1002, 1003 |
| `date` | Date (YYYY-MM-DD) | Order date | 2025-01-15, 2025-06-22 |
| `product_name` | Text | Name of the product ordered | "Wireless Mouse", "Running Shoes" |
| `category` | Text | Product category | Electronics, Clothing, Home, Sports, Books |
| `price` | Float | Unit price in USD | 29.99, 149.00, 12.50 |
| `quantity` | Integer | Units ordered | 1, 2, 5, 10 |
| `region` | Text | Customer's region | North, South, East, West |
| `customer_email` | Text | Customer email (anonymized) | customer_001@example.com |

## Categories (5)

- **Electronics** -- Laptops, phones, accessories, peripherals
- **Clothing** -- Shirts, shoes, jackets, activewear
- **Home** -- Furniture, kitchen, decor, appliances
- **Sports** -- Equipment, apparel, outdoor gear
- **Books** -- Fiction, non-fiction, technical, educational

## Regions (4)

- North
- South
- East
- West

## Sample Rows

```csv
order_id,date,product_name,category,price,quantity,region,customer_email
1001,2025-01-05,Wireless Mouse,Electronics,29.99,2,North,customer_001@example.com
1002,2025-01-07,Running Shoes,Sports,89.99,1,South,customer_002@example.com
1003,2025-01-07,Python Cookbook,Books,45.00,1,East,customer_003@example.com
1004,2025-01-10,Standing Desk,Home,349.99,1,West,customer_004@example.com
1005,2025-01-12,Yoga Mat,Sports,24.99,3,North,customer_005@example.com
```

## How to Generate This Dataset

If you need to regenerate or customize the dataset, use this Claude Code prompt:

```
Create a Python script that generates an e-commerce CSV dataset with 500 rows.

Columns: order_id, date, product_name, category, price, quantity, region, customer_email

Rules:
- order_id: sequential starting from 1001
- date: random dates between 2025-01-01 and 2025-12-31, 
  with more orders in Q4 (holiday season)
- product_name: realistic product names, 8-12 unique products per category
- category: Electronics, Clothing, Home, Sports, Books 
  (Electronics should be ~30% of orders, others roughly equal)
- price: realistic prices for each category 
  (Electronics $20-500, Clothing $15-150, Home $25-400, 
  Sports $15-200, Books $10-60)
- quantity: mostly 1-3, occasionally up to 10
- region: North, South, East, West (roughly equal distribution, 
  North slightly higher)
- customer_email: customer_XXX@example.com pattern

Save to: data/ecommerce_orders.csv
Print summary stats after generating.
```

## What Students Will Build With This Data

During the Sunday build session, students use this dataset to create a Data Dashboard featuring:

1. **CSV Upload** -- Upload this file through the web interface
2. **Summary Cards** -- Total orders, total revenue, average order value, unique categories
3. **Revenue Trend Chart** -- Monthly revenue as a line chart
4. **Category Breakdown** -- Revenue by category as a doughnut chart
5. **Regional Comparison** -- Revenue by region as a bar chart
6. **Interactive Filters** -- Filter by date range, category, region
7. **AI Query** -- Ask natural language questions about the data
8. **Report Generation** -- One-click executive summary

## Expected Summary Statistics

When correctly imported, students should see approximately:

| Metric | Approximate Value |
|--------|-------------------|
| Total Orders | 500 |
| Total Revenue | Varies (typically $50,000-$150,000) |
| Average Order Value | Varies (typically $100-$300) |
| Unique Categories | 5 |
| Unique Regions | 4 |
| Date Range | Jan 2025 - Dec 2025 |

Exact values depend on the random generation. The important thing is that the data is realistic and varied enough to produce interesting charts and AI analysis.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| CSV will not upload | Check file is saved as UTF-8 CSV (not Excel format) |
| Dates look wrong | Make sure date column is YYYY-MM-DD format |
| Revenue seems off | Revenue = price x quantity per row. Check both columns imported as numbers. |
| Missing rows | Check for empty rows at end of CSV file. Remove any blank lines. |
| Encoding errors | Re-save file as UTF-8 (in Notepad++: Encoding > Convert to UTF-8) |
