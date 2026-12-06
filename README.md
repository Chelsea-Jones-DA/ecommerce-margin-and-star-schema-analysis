# 📊 Global Electronics Retailer: Multi-Table Star Schema & Margin Analysis

An end-to-end Business Intelligence, data sanitation, and dimensional modeling project built in **Microsoft Power BI**. This project transforms five raw, multi-currency retail CSV tables into an audited **1-to-many Star Schema** to analyze gross revenue, net profit margins, channel performance, and geographic trends.

---

## 🎯 Business Objective & Data Challenge

Raw transactional exports from global retail operations often suffer from unnormalized currencies, ambiguous store identifiers, mixed grain tables, and inconsistent data types. 

The goal of this project was to audit, clean, and model five raw datasets (`Sales`, `Products`, `Customers`, `Stores`, and `Exchange Rates`) into a single source of truth capable of answering:
* What is the retailer's true **USD Gross Revenue**, **Net Profit**, and **Profit Margin %** across multi-year operations?
* How does revenue split between **In-Store** locations and **Online** orders (`StoreKey = 0`)?
* Which product categories and physical countries drive the highest revenue and profitability?

---

## 🔄 Before & After: Data Sanitation & Schema Transformation

### 📸 Before Cleaning (Raw CSV Exports & Unmodeled Tables)
Initial data profiling revealed raw flat files requiring currency standardization, relational key validation, and removal of ambiguous store mappings (`StoreKey = 0` representing Online orders rather than missing store records).

![Raw CSV Data Before Cleaning - View 1](<screenshots/Before 1.png>)


![Raw CSV Data Before Cleaning - View 2](<screenshots/Before 2.png>)

### 📸 After Cleaning (Normalized 1-to-Many Star Schema)
After auditing and transforming the tables in **Power Query**, all dimension tables (`Products`, `Customers`, `Stores`, `Exchange Rates`, and a dedicated DAX `Dates` calendar) filter down into the central `Sales` fact table using clean single-directional `1-to-many` relationships, paired with an isolated `_Measures` table.

* **Dataset Scale & Source:** Modeled **62,884 transactional sales lines** (`26,326` unique orders) alongside dimension tables for `Products` (2,517 SKUs), `Customers` (15,266 records), `Stores` (67 locations), and historical `Exchange Rates` (11,215 daily rates). *Source: Maven Analytics Data Playground.*

![Final Star Schema Model](<screenshots/Final star schema.png>)

---

## 🧹 Key Data Sanitation & Modeling Steps

* **Multi-Currency Standardization (USD):** Normalized international transactions into USD by linking historical exchange rates by transaction date and currency code.
* **Online Channel Logic (`StoreKey = 0`):** Validated that `StoreKey = 0` denotes legitimate e-commerce transactions rather than orphaned keys; created a calculated `Channel` column (`"Online"` vs. `"In-Store"`) and preserved `null` delivery dates for in-store pickups.
* **Geographic Visual Filtering:** Excluded `"Online"` from physical country rankings so brick-and-mortar market performance (`United States`, `United Kingdom`, `Germany`, `Canada`, etc.) is evaluated accurately.
* **Strict Number & Unit Formatting:** Standardized currency measures (`$#,##0.00`), margin percentages (`0.0%`), and order/unit counts (`#,##0`) across cards, tables, and hover tooltips to eliminate unit confusion.

---

## 📈 Executive Dashboard & Key Findings

### Page 1: Executive Summary
* **$55.76M Gross Revenue (USD)** and **$32.66M Net Profit (USD)** across **26K Total Orders** and **198K Units Sold**, yielding a **58.6% overall Profit Margin**.
* **Computers** led all categories with **$19.30M** in Gross Revenue (`$11.28M` Net Profit; `58.43%` margin), followed by **Home Appliances** (**$10.80M**) and **Cameras and Camcorders** (**$6.52M**).

![Executive Summary Dashboard](<screenshots/Executive Summary.png>)

### Page 2: Trends & Geography
* **Channel Split:** Physical **In-Store** locations drove **80% ($44M)** of total revenue, while **Online** sales accounted for **20% ($11M)**.
* **Growth & Peak Performance:** Order volume, units sold, and revenue grew steadily from 2016 to a **2019 peak** (`$18.3M` Gross Revenue / `$10.7M` Net Profit) before declining in 2020–2021.
* **Top Physical Markets:** The **United States** led global store revenue, outpacing the **United Kingdom**, **Germany**, and **Canada**.

![Trends and Geography Dashboard](<screenshots/Trends and Geography.png>)

---

## 📂 Repository Contents

* dataraw -                    Raw source CSV files prior to Power Query cleaning

* screenshots -                Before/after raw data captures, star schema, and dashboard visuals

* ecommerce_star_schema.pbix - Complete Power BI Desktop file (.pbix)

* README.md -                  Project documentation, sanitation workflow, and insights

---

## 🧮 Core DAX Measures

```dax
Gross Revenue (USD) = 
SUMX(
    Sales,
    Sales[Quantity] * RELATED(Products[Unit Price USD])
)

Net Profit (USD) = 
SUMX(
    Sales,
    Sales[Quantity] * (RELATED(Products[Unit Price USD]) - RELATED(Products[Unit Cost USD]))
)

Profit Margin % = 
DIVIDE([Net Profit (USD)], [Gross Revenue (USD)], 0)

Total Orders = 
DISTINCTCOUNT(Sales[Order Number])

Total Sales = 
SUM(Sales[Quantity])
