# 🛒 Cairo Retail Hub — Q3 2026 Market Performance Dashboard

An end-to-end Business Intelligence solution built in Microsoft Excel (Power Query, Data Model, Power Pivot, and DAX) to replace legacy manual `SUMIF` spreadsheets and deliver dynamic, relational retail analytics for the Egyptian market.

![Dashboard Preview](docs/dashboard_preview.png)

---

## 📊 Project Overview

Layla Mansour (Regional Retail Director) required a scalable reporting infrastructure to analyze Q3 performance across multiple governorates and product categories. This project transitions raw transactional logs and dimension tables into a centralized relational model, providing leadership with actionable insights and interactive filtering capabilities.

## 🛠️ Technologies & Skills Demonstrated

- **Power Query (ETL):** Data ingestion, cleaning, handling null values in discount fields, and enforcing proper data types.
- **Excel Data Model (Star Schema):** Establishing one-to-many relational modeling using primary keys (`StoreID`, `ProductIDs`).
- **Power Pivot & DAX:** Writing calculated columns using the `RELATED()` function (`Total Revenue EGP = Quantity * UnitPrice_EGP`).
- **Pivot Tables & Charts:** Aggregating data, applying percentage metrics (_% of Grand Total_), and building multi-chart executive dashboards.
- **Interactive UI/UX:** Implementing synchronized Slicers with Report Connections and formatting charts to corporate design standards.

---

## 📈 Key Insights Discovered

1. **Geographic Concentration:** Cairo (34.7%) and Giza (25.6%) account for over 60% of total revenue, highlighting key regional hubs for Q4 marketing allocation.
2. **Category Polarization:** Electronics (50.6%) and Home Appliances (34.0%) drive nearly 85% of total sales volume.
3. **Temporal Growth:** Revenue dipped slightly in August before surging to approximately EGP 7.0M in September, signaling strong momentum heading into Q4.

---

## 🗂️ Repository Structure

```text
├── data/                       # Raw transactional and dimension CSVs
├── dashboard/                  # Final Excel workbook with Data Model & Pivot tables
├── docs/                       # Visual assets (Dashboard screenshots)
├── Executive_Summary.md        # Detailed analytical report for leadership
└── README.md                   # Project documentation
```
