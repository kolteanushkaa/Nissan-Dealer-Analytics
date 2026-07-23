1. Project Title
# 🚗 Nissan Dealer & Sales Intelligence Platform
2. Tagline
An end-to-end Microsoft Fabric and Power BI analytics platform for monitoring Nissan dealer performance, vehicle sales, inventory, pricing, customer insights, warranty, and forecasting.
3. Project Overview
## 📌 Project Overview

This project demonstrates how Microsoft Fabric and Power BI can be used to build a modern automotive analytics platform.

The solution integrates sales, inventory, dealer, customer, and warranty data into a centralized reporting platform using Microsoft Fabric's Lakehouse architecture.

Business users can analyze KPIs, compare dealer performance, monitor inventory, and forecast future sales using interactive Power BI dashboards.
4. Business Problem
## 🎯 Business Problem

Nissan operates through hundreds of dealerships across multiple regions.

Business teams require a centralized analytics platform to:

- Monitor vehicle sales
- Compare dealer performance
- Analyze inventory
- Track customer trends
- Monitor warranty claims
- Forecast future sales
- Replace manual Excel reporting
5. Solution
## ✅ Solution

The project uses Microsoft Fabric to build a modern analytics platform.

The workflow includes:

- Data Ingestion
- Data Cleaning
- Lakehouse
- Warehouse
- Semantic Model
- Power BI Reporting
6. Tech Stack

Create a table.

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| Microsoft Fabric | Data Platform |
| OneLake | Central Storage |
| Lakehouse | Analytics Storage |
| Warehouse | Reporting Database |
| SQL Server | Source Database |
| Power BI | Dashboards |
| Power Query | ETL |
| PySpark | Data Processing |
| DAX | Business Calculations |
| Git | Version Control |
7. Architecture

For now:

## 🏗 Architecture

ERP / CRM

↓

SQL Server

↓

Microsoft Fabric

↓

OneLake

↓

Lakehouse

↓

Warehouse

↓

Semantic Model

↓

Power BI

↓

Power BI Service

Later, you'll replace this with a proper diagram.

8. Star Schema
## ⭐ Data Model

Dimension Tables

- DimDealer
- DimCustomer
- DimVehicle
- DimDate
- DimRegion

Fact Tables

- FactSales
- FactInventory
- FactWarranty
- FactDealerTarget
9. Dashboards
## 📊 Dashboard Pages

- Executive Dashboard
- Dealer Dashboard
- Sales Dashboard
- Inventory Dashboard
- Customer Dashboard
- Warranty Dashboard
- Pricing Dashboard
- Forecast Dashboard
10. KPIs
## 📈 KPIs

- Revenue
- Profit
- Profit Margin
- Sales
- Dealer Rank
- Inventory Turnover
- Average Selling Price
- Customer Retention
- Warranty Claim Rate
11. Repository Structure
## 📂 Repository Structure

Dataset/

SQL/

PowerBI/

Fabric/

PySpark/

PowerQuery/

DAX/

Documentation/

Architecture/
12. Future Enhancements
## 🚀 Future Enhancements

- Direct Lake
- Incremental Refresh
- Deployment Pipelines
- Real-Time Streaming
- AI-powered Sales Forecasting
13. Author
## 👩‍💻 Author

Anushka Kolte

Artificial Intelligence & Machine Learning Engineer

Pune, India