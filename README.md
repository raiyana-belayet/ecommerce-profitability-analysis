# E-Commerce Sales & Profitability Analytics
**Data-Driven Insights into Retail Performance, Risk, and Customer Segmentation**

## Project Overview
This project analyzes a dataset of 1,500 retail transactions to identify growth opportunities and operational inefficiencies. By moving beyond "Vanity Metrics" (Total Sales) and focusing on **Net Profitability**, **Average Order Value (AOV)**, and **Loss Detection**, this analysis provides actionable strategies for business optimization.

## Key Business Insights (Data-Verified)

* **The VIP Segment:** **Small Business** owners are the primary drivers of value, contributing the largest share of total profit (**34.7%**) and maintaining the highest **Average Order Value (AOV)** of over **$632** per transaction.
* **Operational Hotspot:** The highest average sales per transaction occur in the **Beauty category on Mondays ($754)**, suggesting a specific start-of-week restocking behavior.
* **The Revenue-Risk Paradox:** While **Electronics** is the top revenue generator ($250k+), it is also the **leading loss-maker**, accounting for the majority of the **113 loss-making orders** identified.
* **Efficiency MVP:** The **South Region** is the most efficient, achieving the highest profit margins despite having lower total sales volume than the West.
* **Fall Profit Squeeze:** During **September and October**, revenue spikes significantly, but net profit remains stagnant, indicating rising acquisition or logistics costs during the autumn season.

---

## Visual Analysis

### 1. Revenue vs. Profit Trends
![Monthly Performance](Monthly_Performance.png)
*Visualizing seasonality and the gap between gross revenue and net profit.*

### 2. Category Revenue Breakdown
![Revenue by Category](Revenue_by_Category.png)
*Identifying "Volume Drivers" versus niche categories.*

### 3. Regional Efficiency Matrix
![Regional Efficiency](Regional_Efficiency.png)
*A scatter plot mapping Sales vs. Profit Margin % to find the most efficient geographical markets.*

### 4. Profit Share by Segment
![Profit by Segment](Profit_by_Segment.png)
*A pie chart showing that Small Businesses (34.7%) lead the company's profitability.*

### 5. Sales Heatmap (Day vs. Category)
![Sales Heatmap](Sales_Heatmap_Day_vs_Category.png)
*Heatmap pinpointing the Beauty/Monday peak for targeted marketing.*

### 6. Risk Analysis: Loss Frequency
![Loss Frequency](Loss_Making_Orders_Frequency.png)
*Identifying "Revenue Leaks" where orders result in a net financial loss (Total Loss: $1,560.45).*

### 7. Average Order Value (AOV)
![AOV by Segment](Average_Order_Value_Segment.png)
*Comparing spend-per-transaction across Customer Segments.*

---

## Tech Stack
* **Python 3.x**
* **Pandas:** Data manipulation and cleaning.
* **Matplotlib & Seaborn:** Advanced statistical data visualization.
* **Jupyter Notebook:** Interactive environment for analysis.

## Project Structure
* `E-commerce_Sales_Insights_Analysis.ipynb`: The main analytical engine and visualization code.
* `ecommerce_sales_analysis.csv`: The raw transactional dataset.
* `*.png`: Exported high-resolution visualizations for the executive report.

## Final Recommendation
To maximize ROI, the business should pivot marketing efforts toward **Small Business** loyalty programs and capitalize on **Monday** shopping trends. Additionally, a logistics audit of the **Electronics** category is required to minimize the high frequency of loss-making orders.

---
*Developed as part of a Data Analytics Portfolio.*