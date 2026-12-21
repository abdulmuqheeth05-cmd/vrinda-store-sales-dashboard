# Vrinda Store Annual Sales Report 2022

An interactive Excel dashboard analysing Vrinda Store's 2022 sales across customers, states, channels and order status.

![Vrinda Store dashboard](!<img width="1592" height="625" alt="dashboard" src="https://github.com/user-attachments/assets/31e37d55-42f8-47db-afa7-55290a6c56cb" />

.png)

## Objective

To understand who buys from the store, where they buy and how sales vary by month, so that 2023 sales can be planned better.

## Questions Answered

- How do sales and orders compare month by month?
- Who spends more, men or women?
- Which age group and gender order the most?
- Which states and channels contribute the most?
- What share of orders is delivered, returned, cancelled or refunded?

## Dataset

31,047 rows and 21 columns, covering order, customer (gender, age), product (SKU, category, size), channel, amount (INR), status and shipping location.

## Tools and Techniques

- **Excel formulas:** `IF` to create age groups (Teenager: under 30, Adult: 30–49, Senior: 50+) and `TEXT` to extract the month
- **Pivot tables and pivot charts** for the analysis
- **Slicers** to filter by month, channel and category
- **KPI cards** for the headline numbers

## Key Metrics

| Metric | Value |
|---|---|
| Total sales | ₹21.18M |
| Total order lines | 31,047 |
| Unique order IDs | 28,471 |
| Average value per order line | ₹682 |
| Delivered | 92.3% |
| Return rate | 3.4% |

## Key Insights

- **Women drive sales:** they account for 64% of sales value.
- **Adult women are the largest segment:** they place 34.6% of order lines.
- **Three channels dominate:** Amazon (35.5%), Myntra (23.4%) and Flipkart (21.6%) make up about 80% of order lines.
- **Top states:** Maharashtra, Karnataka and Uttar Pradesh lead. The top five, including Telangana and Tamil Nadu, contribute about 53% of sales.
- **Top categories:** Set and kurta together make up about 73% of sales.
- **Monthly trend:** March is the highest month (₹1.93M) and November the lowest (₹1.62M).

## Recommendations

Target women aged 30–49 in Maharashtra, Karnataka and Uttar Pradesh with offers on Amazon, Myntra and Flipkart, focusing on sets and kurtas.

## Notes on the Data

- Sales totals include cancelled, returned and refunded orders. Delivered sales are ₹19.71M.
- The dashboard's "Total Orders" and "Avg Order Value" are calculated per order line, not per unique order ID.
- Dates fall only on the 4th, 5th and 6th of each month, which suggests day and month may be swapped. Treat the monthly trend with caution.

## How to Use

1. Download `Vrinda_Store_Data_Analysis.xlsx`.
2. Open it in desktop Microsoft Excel.
3. Go to the **Vrinda Store Report 2022** sheet and use the slicers to filter.
