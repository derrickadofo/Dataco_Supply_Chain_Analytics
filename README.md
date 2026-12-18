# DataCo Smart Supply Chain — End-to-End BI Analysis & Management Reporting

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%7C%20Service-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL](https://img.shields.io/badge/SQL-Staging%20%26%20ETL-336791?logo=postgresql&logoColor=white)](sql/dataco_staging.sql)
[![DAX](https://img.shields.io/badge/DAX-Star%20Schema%20%26%20Calc%20Groups-0078D4)](dax/dataco_measures.dax)

> **Language / Sprache:** English | [Deutsch](README_DE.md)

## Executive Summary
This enterprise-grade Business Intelligence project analyzes the **DataCo Smart Supply Chain Dataset** (180,519 order lines, 65,752 unique orders) to deliver actionable insights for executive leadership. Built around a clean **Star Schema** in Power BI, the report answers critical business questions across revenue growth, logistics bottlenecks, discount erosion, and order-level operational audits.

---

## Key Business KPIs

| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Revenue (Sales)** | **$36.78M** | +0.9% YoY growth ($36.45M prior year) |
| **Total Profit** | **$3.97M** | 12.00% overall profit margin |
| **Total Orders** | **65,752** (~66K) | 63K fulfilled orders (4.34% cancellation rate) |
| **Total Loss (Negative Margin)** | **-$3.88M** | 25K loss-making orders (-11.75% loss share) |
| **Effective Discount Rate** | **10.14%** | $3.73M total discount granted |
| **Late Delivery Rate** | **54.82%** | Avg. actual shipping duration: 3.50 days |
| **Critical Order Rate** | **37.49%** | Orders with severe profit loss or delay risk |

---

## Report Architecture (5 Pages)

1. **Title Page (Womit fangen wir an?)**  
   Executive navigation hub guiding stakeholders to the 4 core business questions.
2. **Executive Overview**  
   Tracks global sales ($36.78M), profit ($3.97M), order volume trends (2015–2018), category performance, and top revenue regions (*Western Europe $5.9M*, *Central America $5.7M*, *South America $3.0M*).
3. **Supply Chain & Logistics (Lieferkette & Logistik)**  
   Evaluates SLA compliance across shipping modes (*Same Day*, *First Class*, *Second Class*, *Standard Class*), late delivery trends over time, regional bottlenecks (*Western Europe 55.79%*, *Southeast Asia 55.58%*), and a **Decomposition Tree** root-cause explorer.
4. **Profitability & Discount Risk (Profitabilität & Diskontrisiko)**  
   Visualizes margin erosion via a **Discount vs. Profit Margin Scatter Plot** (Target Zone vs. Danger Zone), regional customer segment losses (*Consumer*, *Corporate*, *Home Office*), and **Key Influencers AI** showing how late deliveries negatively impact profit margin.
5. **Detailed Audit & Drillthrough**  
   Line-item audit matrix with dynamic `Time Intelligence` Calculation Group columns (*Current*, *Prior Year*, *YoY Variance*) enabling managers to inspect exact problem orders (`order_id`), gross revenue, profit, loss, and cancellation rates.

---


---

## Dashboard Previews

### 1. Title Page & Navigation Hub
![Title Page](docs/images/01_Title_Page.png)

### 2. Executive Overview
![Executive Overview](docs/images/02_Executive_Overview.png)

### 3. Supply Chain & Logistics
![Supply Chain & Logistics](docs/images/03_Supply_Chain_Logistics.png)

### 4. Profitability & Discount Risk
![Profitability & Discount Risk](docs/images/04_Profitability_Discount_Risk.png)

### 5. Detailed Audit & Drillthrough
![Drillthrough Audit](docs/images/05_Drillthrough_Audit.png)

> Full report export (PDF) and project documentation (DOCX) are located in the [`docs/`](docs/) folder.

---

## Technical Stack & Data Model

* **Data Ingestion & Staging (`sql/`):** SQL staging table (`stg_dataco_supply_chain`) handling strict data typing (`NUMERIC(12,2)`, `INT`, `VARCHAR`) and pre-cleaning prior to Power BI import.
* **ETL & Power Query (M):** Fixed decimal currency typing, text normalization (`Trim`/`Clean`), GDPR column removal (`customer_email`, `customer_password`, image URLs), and null-value handling.
* **Star Schema:**
  * **Fact Table:** `fact_order_line`
  * **Dimension Tables:** `Dim_Date`, `dim_customer`, `dim_product`, `dim_shipping`, `dim_payment`, `dim_order_details`
* **DAX Optimization:**
  * Consolidated redundant time-intelligence measures (`_PY`, `_YoY_Growth_%`, `_YTD`) into a single **`Time Intelligence` Calculation Group** (`Current`, `Prior_Year`, `YoY_Variance`, `YoY_Growth_%`).
  * Added numeric sort key `YearMonthSort` in `Dim_Date` to enforce chronological chart sorting.

---

## Repository Structure

```text
DataCo_SupplyChain_BI_Project/
├── README.md                  # English project documentation
├── README_DE.md               # German project documentation (Deutsch)
├── .gitignore                 # Standard Power BI / OS ignore rules
├── sql/
│   └── dataco_staging.sql     # SQL staging & table schema script
├── dax/
│   ├── dim_date.dax           # Chronologically sorted DAX Date Table
│   ├── dataco_measures.dax    # Core & Drillthrough Audit DAX measures
│   └── calculation_groups.dax # Time Intelligence Calculation Group logic
├── docs/
│   └── images/                # Place dashboard screenshots & PDF exports here
├── powerbi/
│   └── .gitkeep               # Place your .pbix file here
└── data/
    └── .gitkeep               # Place raw CSV / dataset link here
```

## Strategic Recommendations
1. **Renegotiate Carrier SLAs:** Prioritize *First Class* (100% late risk in selected paths) and *Second Class* carriers in **Western Europe** and **Southeast Asia**.
2. **Enforce Discount Caps:** Cap discounts at **10.14%** to prevent orders from slipping into the *Danger Zone* (negative profit margin).
3. **Prioritize P1 Orders:** Use the Drillthrough Audit page to immediately resolve orders that are both **loss-making** and **late delivered**.

---
*Author: Business Intelligence Analyst Portfolio Project (October 2026)*
