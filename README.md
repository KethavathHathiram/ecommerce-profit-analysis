# E-commerce Profit Analysis (Excel)

**Why did profit fall when sales went up?**

This project analyses two years of online store orders. It uses a practice dataset, not real company data.

![Dashboard](Dashboard.png)

## Tools
Excel, Power Query, Power Pivot, DAX, PivotTables and PivotCharts

## Results

| | 2025 | 2026 |
|---|---|---|
| Sales | ₹1.44 crore | ₹2.08 crore |
| Profit | ₹38.04 lakh | ₹30.22 lakh |
| Margin | 26.4% | 14.5% |

## Key findings
1. Electronics margin fell from 18.0% to 1.3%, while its average discount rose from 8.1% to 23.8%.
2. Fashion returns in the North region rose from 11.0% to 27.9%.
3. Champion customers are 23% of buyers and bring 61% of sales.
4. A 10% limit on all 2026 discounts could add about ₹22.4 lakh profit, if sales volume stayed the same.

## Steps
1. Cleaned and combined the data in Power Query (12,000 orders).
2. Built a data model linking orders, products and customers.
3. Created DAX measures: Total Sales, Total Profit, Margin and Return Rate.
4. Analysed by year, category and region with PivotTables.
5. Grouped customers with RFM analysis.
6. Tested a discount limit and built a dashboard.

## Recommendations
- Limit Electronics discounts and check margin every month.
- Find out why Fashion orders are returned in the North.
- Reward Champion customers and send offers to At Risk customers.

## Files
- `ecommerce-project.xlsx` - the full analysis and dashboard
- `ecommerce_practice_data.xlsx` - the raw data
