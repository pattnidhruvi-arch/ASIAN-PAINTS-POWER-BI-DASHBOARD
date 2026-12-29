
# 🎨 ASIAN PAINTS – PAINT INSIGHTS

### Executive Business Intelligence Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-purple?style=for-the-badge)

---

## 🏠 Dashboard Home Page

<p align="center">
  <img src="./home.png" width="100%" alt="Dashboard Home Page">
</p>

---

## 📌 Project Overview

The **Asian Paints – Paint Insights Executive Dashboard** is a Business Intelligence project designed using Microsoft Power BI.

This project aims to transform raw business data into meaningful insights and provide a comprehensive view of sales, regional performance, product analytics, dealer performance, inventory, and business trends.

The dashboard is designed to support data-driven decision-making through professional visualizations and centralized business reporting.

---

## 🎯 Project Objectives

- Monitor overall business performance.
- Analyze sales, revenue, costs and profitability.
- Identify regional growth opportunities.
- Evaluate product and category performance.
- Monitor dealer performance.
- Analyze inventory and stock availability.
- Understand historical sales trends.
- Support future business planning and forecasting.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard Development |
| Power Query | Data Cleaning & Transformation |
| DAX | Business Calculations |
| Data Modeling | Table Relationships |
| Data Visualization | Performance Reporting |
| GitHub | Project Documentation |

---

# 📊 Dashboard Pages

## 1️⃣ Executive Overview

<p align="center">
  <img src="./overview.png" width="100%" alt="Executive Overview">
</p>

The Executive Overview page is designed to provide a consolidated summary of overall business performance.

### Key Analysis

- Total Sales
- Total Cost
- Total Profit
- Net Sales
- Closing Stock
- Sales Quantity
- Sales Performance Trends
- Key Business Indicators

---

## 2️⃣ Regional Performance

<p align="center">
  <img src="./regional.png" width="100%" alt="Regional Performance">
</p>

The Regional Performance page focuses on understanding business performance across geographical regions.

### Key Analysis

- Region-wise Sales
- State-wise Performance
- Regional Profitability
- Geographical Sales Distribution
- Top Performing Regions
- Regional Growth Opportunities
- Sales Target Comparison

---

## 3️⃣ Product Analytics

<p align="center">
  <img src="./product.png" width="100%" alt="Product Analytics">
</p>

The Product Analytics page is designed to evaluate product performance, demand, profitability and sales contribution.

### Key Analysis

- Product-wise Sales
- Category-wise Performance
- Product Profitability
- Sales Quantity
- Product Demand
- Inventory Analysis
- Product Performance Comparison

---

## 4️⃣ Dealer Performance

<p align="center">
  <img src="./dealer.png" width="100%" alt="Dealer Performance">
</p>

The Dealer Performance page focuses on analyzing dealer-level business activities and sales contributions.

### Key Analysis

- Dealer-wise Sales
- Dealer Profitability
- Dealer Performance Ranking
- Dealer Visits
- Target Achievement
- Regional Dealer Distribution
- Dealer Growth Opportunities

---

## 5️⃣ Trends & Forecasting

<p align="center">
  <img src="./trends.png" width="100%" alt="Trends and Forecasting">
</p>

The Trends & Forecasting page is designed to analyze historical sales patterns and support future business planning.

### Key Analysis

- Monthly Sales Trends
- Yearly Business Performance
- Seasonal Sales Patterns
- Revenue Growth
- Historical Performance
- Sales Forecasting
- Future Business Opportunities

---

## 🗂️ Data Model

### Dimension Tables

| Table Name | Description |
|---|---|
| DimCustomer | Customer Information |
| DimDate | Date and Time Information |
| DimDealer | Dealer Details |
| DimProduct | Product Information |
| DimRegion | Geographical Information |

### Fact Tables

| Table Name | Description |
|---|---|
| FactSales | Sales Transactions |
| FactInventory | Inventory Information |
| FactDealerVisits | Dealer Visit Records |
| FactTargets | Business Targets |

---

## 📈 Key Performance Indicators

| KPI | Description |
|---|---|
| Total Sales | Overall Sales Revenue |
| Total Cost | Total Business Cost |
| Total Profit | Overall Profitability |
| Profit Margin | Profitability Percentage |
| Net Sales | Sales After Discounts |
| Closing Stock | Available Inventory |
| Total Quantity | Total Units Sold |
| Target Achievement | Actual vs Target Performance |

---

## 🧮 Suggested DAX Measures

### Total Sales

```dax
Total Sales = SUM(FactSales[SalesAmount])
```

### Total Cost

```dax
Total Cost = SUM(FactSales[CostAmount])
```

### Total Profit

```dax
Total Profit = SUM(FactSales[ProfitAmount])
```

### Net Sales

```dax
Net Sales = SUM(FactSales[NetSales])
```

### Profit Margin

```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

### Total Quantity

```dax
Total Quantity = SUM(FactSales[Quantity])
```

---

## ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning
3. Data Transformation
4. Power Query Processing
5. Data Modeling
6. DAX Calculations
7. KPI Development
8. Dashboard Designing
9. Data Visualization
10. Business Performance Analysis
11. GitHub Documentation

---

## 🎨 Dashboard Design

- Premium Executive Dashboard Layout
- Custom Home Page
- Professional Color Palette
- Sidebar Navigation
- Business KPI Cards
- Consistent Page Layouts
- Modern Data Visualization
- User-Friendly Reporting Interface

---

## 💡 Business Benefits

- Improved Decision-Making
- Sales Performance Monitoring
- Regional Business Planning
- Product Portfolio Evaluation
- Dealer Performance Management
- Inventory Monitoring
- Revenue and Profitability Analysis
- Business Growth Planning

---

## 🚀 Future Enhancements

- Advanced Sales Forecasting
- Automated Data Refresh
- Power BI Service Deployment
- Dynamic KPI Indicators
- Advanced Drill-Through Analysis
- Customer Segmentation
- Mobile-Friendly Dashboard
- Real-Time Business Reporting

---

## 📁 Repository Structure

```text
ASIAN-PAINTS-POWER-BI-DASHBOARD/
│
├── README.md
├── home.png
├── overview.png
├── regional.png
├── product.png
├── dealer.png
└── trends.png
```

---

## 📝 Project Note

This is an independent Power BI portfolio project. The dashboard design previews are illustrative mockups and do not represent verified Asian Paints financial results.

---

## 🏆 Conclusion

The Asian Paints – Paint Insights Executive Dashboard demonstrates the application of Business Intelligence, Data Analytics, Data Modeling, and Power BI visualization techniques.

This project provides a foundation for transforming complex business data into structured reports and supporting informed business decisions.

---

## 👩‍💻 Author

### DHRUVI PATTNI

**Power BI | Data Analytics | Business Intelligence**

[GitHub Profile](https://github.com/pattnidhruvi-arch)

---

<p align="center">
  ⭐ THANK YOU FOR VISITING MY PROJECT ⭐
</p>
