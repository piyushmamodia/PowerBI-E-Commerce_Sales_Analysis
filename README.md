# 🛒 E-Commerce Sales \& Business Analytics Dashboard | Power BI
## 📌 Project Overview

This project focuses on analyzing e-commerce business performance using Microsoft Power BI. The dashboard provides insights into sales, profit, orders, customers, product categories, geographical performance, payment methods, and sales channels.

The objective of this project is to transform raw e-commerce transactional data into meaningful business insights using data cleaning, data modeling, DAX calculations, and interactive visualizations.

## Dashboard Preview
https://github.com/piyushmamodia/PowerBI-E-Commerce_Sales_Analysis/blob/ece061994e9ea329fe1a40729fea490eabf13933/Screenshot%20(7).png

## 🎯 Business Objectives

- Analyze overall sales and profitability.
- Monitor total orders and customer performance.
- Identify top-performing product categories.
- Compare sales performance across different regions.
- Understand customer segment contributions.
- Analyze payment method preferences.
- Evaluate sales performance across different channels.
- Track monthly sales and profit trends.

## 🛠️ Tools \& Technologies

- **Microsoft Excel:** Dataset preparation and data storage.
- **Power Query:** Data cleaning and transformation.
- **Power BI:** Data modeling and dashboard development.
- **DAX:** Calculated measures and business metrics.
- **Data Visualization:** Interactive charts, KPI cards, slicers, and map visualization.

## 📂 Dataset Description

The project uses an e-commerce dataset containing 5,000 transactional records and 6 dimension tables.

### 1\. Fact Table – FactSales

Contains transactional sales information.

Important columns:

- OrderID
- OrderLineKey
- DateKey
- CustomerKey
- ProductKey
- GeoKey
- PaymentKey
- ChannelKey
- Quantity
- UnitPrice
- DiscountPct
- GrossSales
- DiscountAmount
- NetSales
- ShippingCost
- TotalCost
- Profit
- OrderStatus
- ReturnedFlag

### 2\. Dimension Tables

| Dimension Table | Description |
| --- | --- |
| DimDate | Date, Year, Quarter, Month, Week |
| DimCustomer | Customer details and segments |
| DimProduct | Product names, categories, brands |
| DimGeography | City, State, Region, Country |
| DimPayment | Payment methods |
| DimChannel | Sales channels |

## 🔄 Data Cleaning \& Transformation

Data cleaning and transformation were performed using Power Query.

Key activities:

- Checked and corrected data types.
- Reviewed data quality and column values.
- Prepared dimension and fact tables.
- Ensured matching key columns for relationships.
- Prepared date-related columns for time-based analysis.

## 🏗️ Data Modeling

Implemented a **Star Schema Data Model** by connecting six dimension tables with the FactSales table.

Relationships:

- FactSales → DimDate
- FactSales → DimCustomer
- FactSales → DimProduct
- FactSales → DimGeography
- FactSales → DimPayment
- FactSales → DimChannel

Relationship configuration:

- Cardinality: Many-to-One (*:\1)
- Cross Filter Direction: Single
- Active Relationships: Yes

## 📊 DAX Measures Created

Created DAX measures to calculate important business KPIs:

1. Total Sales
2. Total Orders
3. Total Profit
4. Total Quantity
5. Unique Customers
6. Average Order Value (AOV)

Example DAX formulas:

**Total Sales**

``` dax
Total Sales = SUM(FactSales[NetSales])
```

**Total Profit**

``` dax
Total Profit = SUM(FactSales[Profit])
```

**Total Orders**

``` dax
Total Orders = DISTINCTCOUNT(FactSales[OrderID])
```

**Total Quantity**

``` dax
Total Quantity = SUM(FactSales[Quantity])
```

**Unique Customers**

``` dax
Unique Customers = DISTINCTCOUNT(FactSales[CustomerKey])
```

**Average Order Value**

``` dax
Avg Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

## 📈 Dashboard Visualizations

The interactive dashboard includes six major analytical visualizations:

| Visualization | Analysis |
| --- | --- |
| Monthly Sales \& Profit Trend | Monthly business performance |
| Region-wise Sales \& Profit | Geographical performance |
| Payment Method Analysis | Sales contribution by payment method |
| Category-wise Sales \& Profit | Product category performance |
| Customer Segment Analysis | Customer segment contribution |
| Sales Channel Analysis | Channel-wise sales performance |
| State-wise Orders Map | Geographical order distribution |

## 🎛️ Interactive Slicers

The dashboard includes interactive slicers:

- Year
- Month
- Product Category
- Region

These slicers allow users to filter the dashboard and explore business performance across different dimensions.

## 💡 Business Value

This dashboard helps business stakeholders to:

- Monitor key business performance indicators.
- Understand sales and profit trends.
- Compare regional and category-wise performance.
- Evaluate customer segments and purchasing patterns.
- Understand payment method and sales channel contributions.
- Make data-driven business decisions.

## 📁 Project Files

- `Ecommerce_PowerBI_Practice_Project.xlsx` – Source dataset containing Fact and Dimension tables.
- `E-Commerce Sales & Business Analytics Dashboard.pbix` – Power BI dashboard file.

## 👨‍💻 Author

**Piyush Mamodia**

Aspiring Data Analyst | SQL | Power BI | Advanced Excel


