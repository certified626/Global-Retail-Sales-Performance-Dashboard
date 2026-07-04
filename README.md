# Global Retail Sales Performance Dashboard

## 📊 Project Overview
This repository contains a dynamic, end-to-end Business Intelligence dashboard built natively within Microsoft Excel. The project transforms over 100,000 rows of raw retail data into an interactive executive interface designed to track financial performance, evaluate category efficiency, and pinpoint core demographic target segments.

The primary objective is to bridge the gap between heavy, unorganized operational records and data-driven strategic planning by visualizing high-level KPIs alongside granular seasonal and categorical trends.

##  Executive Key Metrics
The dashboard aggregates the underlying dataset into four primary performance metrics:
* **Total Revenue:** $85.27M
* **Total Profit:** $32.22M
* **Baseline Profit Margin:** 37.79%
* **Total Volume Sold:** 1,333,705 units

---

## Data Architecture & Pipeline

The project structure is organized inside the repository using the production workbook: `Sales (version 1).xlsx`. The internal data architecture follows a structured layered workflow:

1. **`Sales` / `Working sheet`**: Contains the raw transactional records, covering variables such as transaction dates, customer profiles (age, gender, location), and detailed unit cost/price metrics.
2. **`Pivot Table`**: The analytical engine room where the data model is parsed into four distinct, cross-connected summaries.
3. **`DashBoard`**: The polished user interface that displays interactive visualizations and metric cards, completely stripped of spreadsheet gridlines for an application-style feel.

### Foundational Data Models Built:
* **Master KPI Metric Aggregations:** Anchors the top-level high-value metrics.
* **Monthly Profit Performance:** A chronological time-series analysis evaluating seasonal revenue peaks.
* **Profit Contribution by Category:** A ranked performance summary mapping profitability across core product divisions.
* **Demographic Profit Matrix:** A cross-tabulated view exploring customer age groups (`Youth`, `Young Adults`, `Adults`, `Seniors`) against gender.

---

## 💡 Key Business Insights

* **Demographic Drivers:** The **Adult (35-64)** and **Young Adult (25-34)** cohorts generate the vast majority of the bottom-line profitability, highlighting the most optimal channels for targeted marketing campaigns.
* **Operational Health:** The organization maintains an exceptionally strong overall profit margin of **37.79%**, pointing to healthy pricing strategies relative to unit costs.
* **Dynamic Global Filtering:** By implementing unified **Report Connections** via global `Country` slicers, stakeholders can slice the entire visual canvas across regional domains in real-time.
