# 📊 Retail Sales Analytics: 10 Million Transactions Study

[![Live Report](https://img.shields.io/badge/Report-Live_Demo-brightgreen)](https://seadet-idriszade.github.io/retail-sales-analytics-dashboard/)
[![R](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)

## 📝 Project Overview
This project presents an end-to-end data analytics pipeline performed on a massive retail dataset containing over **10 million transactions**. The study covers high-performance data engineering, descriptive analytics, anomaly detection, and sales forecasting using machine learning.

---

## 🛠 Tech Stack
- **Language:** R (v4.x)
- **Data Engineering:** `data.table` (optimized for large-scale data), `dplyr`, `lubridate`.
- **Visualization:** `ggplot2`, `plotly` (interactive charts), `patchwork`.
- **Machine Learning:** `randomForest` for time-series forecasting.
- **Reporting:** `R Markdown` deployed via GitHub Pages.

---

## 📁 Project Structure
```text
├── data/
│   ├── receipts_sample.csv   # Representative sample of the 10M dataset
│   └── map_sample.csv        # POS and Category mapping metadata
├── scripts/
│   ├── cleaning_process.Rmd  # Initial ETL and Joining logic
│   └── cleaning_step2.R      # Final optimization and formatting
├── sales_analysis.Rmd        # Core descriptive and ML analysis
├── index.html                # Interative visual report (Rendered)
└── README.md                 # Project documentation
```
## 🔍 Key Highlights

### 🚀 High-Performance Data Engineering
Processed a **221 MB RDS file** efficiently using `data.table` for memory optimization. Performed complex joins and transformations on 10 million rows without compromising performance.

### 📈 Advanced Analytics
- **Market Segmentation:** Identified revenue concentration across Network Supermarkets vs. Local Markets.
- **Anomaly Detection:** Spotted critical pricing errors (1000x outliers) and system-driven data spikes (e.g., the "Friday Peak" anomaly).
- **Forecasting:** Developed a Random Forest model to predict revenue for the next 15 days with an **R² > 0.8**.

### 🌍 Regional Insights
Analyzed sales distribution between the capital (Baku) and various regions, highlighting key growth opportunities in the healthcare/pharmacy sector within regional zones.

---

## 🔗 Live Report
Explore the full interactive analysis here:
👉 [**Interactive Analysis Report**](https://seadet-idriszade.github.io/retail-sales-analytics-dashboard/)

---

## 📧 Contact
**Seadet Idriszade**  
[LinkedIn](https://www.linkedin.com/in/seadet-idriszade/) | [GitHub](https://github.com/Seadet-Idriszade)
