# ⚡ Electrical Shop Analysis & Financial Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Financial_Modeling-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **Electrical Shop Analysis & Financial Dashboard** is an integrated Business Intelligence solution built in **Power BI**. It bridges the gap between daily retail sales operations, inventory warehouse management, and financial cash flow streams.

By combining sales invoices, inventory purchase logs, stock transfer histories, daily expense ledgers, cash drawer movements, and bank transaction statements into a unified Power BI model, this solution gives retail shop owners and financial managers complete visibility into profitability, stock availability, cash flow balance, and peak sales hours.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Dashboard Snapshot
![Electrical Shop Analysis Dashboard](dashboard.png)

### 📄 Executive PDF Report & Video Demonstration
- 📄 **[Download / View PDF Executive Report](report.pdf)** - Detailed operational & financial analytical breakdown.
- 🎥 **[Watch MP4 Video Demo Walkthrough](demo.mp4)** - Complete screen walkthrough showcasing interactive filters and financial logic.

---

## 🎯 Business Problem & Key Operational Challenges

Prior to this solution, operational and financial data were managed in siloed spreadsheets and paper receipts:
1. **Inventory Discrepancies**: High-value electrical items (cables, circuit breakers, lighting fixtures) lacked real-time stock status tracking, resulting in unexpected stockouts or inventory surpluses.
2. **Cash Flow vs. Revenue**: High sales volume did not always translate into available liquid cash due to uncollected receivables or unaccounted shop expenses.
3. **Hourly Demand Patterns**: Shop managers lacked visibility into peak foot-traffic hours to optimize staff shift scheduling.

---

## 🏗️ Data Model & ETL Pipeline Architecture

The data transformation was performed in **Power Query**, cleansing 8 operational tables into a dimensional **Star Schema**:

```
                       ┌──────────────────────┐
                       │     Dim_Calendar     │
                       └──────────┬───────────┘
                                  │ (1:N)
 ┌─────────────────┐   (1:N)   ┌──┴───────────┐   (N:1)   ┌─────────────────┐
 │   Dim_Product   ├──────────►│  Fact_Sales  │◄──────────┤  Dim_Customer   │
 └────────┬────────┘           └──▲───────────┘           └─────────────────┘
          │ (1:N)                 │
          ▼                       │ (N:1)
 ┌─────────────────┐           ┌──┴───────────┐
 │ Fact_Inventory  │           │  Fact_Cash    │
 └─────────────────┘           └──────────────┘
```

---

## 📐 DAX Measures & Financial Logic

Key DAX measures designed for inventory and cash flow management:

```dax
// 1. Total Net Sales
Net Sales = SUM(Fact_Sales[Sales Amount]) - SUM(Fact_Sales[Discount Amount])

// 2. Gross Margin %
Gross Margin % = 
VAR GrossProfit = [Net Sales] - SUM(Fact_Sales[Cost of Goods Sold])
RETURN DIVIDE(GrossProfit, [Net Sales], 0)

// 3. Current Stock Valuation
Inventory Value = SUMX(Fact_Inventory, Fact_Inventory[Quantity On Hand] * Fact_Inventory[Unit Cost])

// 4. Net Cash Flow (Inflows minus Outflows)
Net Cash Flow = 
VAR TotalCashIn = CALCULATE(SUM(Fact_Cash[Amount]), Fact_Cash[Type] = "Inflow")
VAR TotalCashOut = CALCULATE(SUM(Fact_Cash[Amount]), Fact_Cash[Type] = "Outflow")
RETURN TotalCashIn - TotalCashOut

// 5. Peak Sales Period Indicator (AM vs PM)
Sales Period = 
IF(HOUR(Fact_Sales[TransactionTime]) < 12, "Morning (AM)", "Afternoon/Evening (PM)")
```

---

## 📈 Dashboard Structure & Analytical Highlights

1. **Executive Overview Page**:
   - Executive KPIs: Total Sales Revenue, Gross Profit Margin %, Stock Valuation, and Net Cash Flow.
   - Monthly sales vs. expense bar charts with interactive drill-down options.

2. **Inventory & Operational Movement Page**:
   - Real-time stock counts, stock transfers between warehouses, stock additions, and shortage flags.
   - Product fast-mover vs. slow-mover analysis to avoid overstocking expensive electrical components.

3. **Finance, Cash Flow & Hourly Patterns Page**:
   - Cash drawer vs. bank transaction reconciliations.
   - Hourly sales distribution chart identifying peak customer shopping windows (e.g., 5 PM - 8 PM).

---

## 💡 Key Actionable Insights

- **Inventory Reorder Automation**: Establish automated minimum stock thresholds for top 20 high-demand electrical components.
- **Staffing Alignment**: Shift 30% of sales staff to evening shifts (4 PM – 9 PM) to align with historical peak transaction volumes.
- **Liquidity Buffer**: Maintain a 15% liquid cash buffer from daily inflows to cover recurring supplier payment deadlines.

---

## 🛠️ How to Open & Run

1. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/electrical-shop-analysis-dashboard.git
   ```
2. Open `dashboard.png` or `report.pdf` to examine the visualizations and report structure.
3. Review `demo.mp4` for a full video walkthrough.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)
