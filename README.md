# 🚦 Road Accident Analysis Dashboard (2021-2022)

## 📌 Project Overview
The objective of this project is to provide the **Ministry of Transport** and other stakeholders with a comprehensive analysis of road accident data for the years 2021 and 2022. The dashboard offers critical insights into casualties, accident severity, and geographical hotspots to facilitate data-driven safety improvements.
---

## 🎯 Key Requirements & KPIs
* **Primary KPIs:** Total Casualties and Total Accidents for the Current Year (CY) with **Year-over-Year (YoY)** growth comparison.
* **Severity Tracking:** Breakdown of casualties by severity: **Fatal**, **Serious**, and **Slight**.
* **Vehicle & Road Analysis:** Identifying which vehicle types and road types (e.g., Single Carriageway) are most involved in accidents.
* **Environmental Insights:** Analysis based on Light Conditions (Day/Night), Weather, and Location (Urban/Rural).

---

## 🛠️ Data Strategy & Modeling

### 1. Data Cleaning & Transformation
* **Value Consistency:** Fixed data entry errors in the `Accident_Severity` column (e.g., corrected "fetal" to "fatal").
* **Data Grouping:** Created custom groups for `Vehicle_Type` to consolidate multiple motorcycle categories into a single **"BIKE"** group for clearer analysis.
* **Light Conditions:** Grouped various dark conditions into a unified **"Dark"** category.

### 2. The Power of the Calendar Table
I implemented a dedicated `Calendar Table` and linked it to the `Accident Date` in the main data. This relationship is crucial for:
* **Time Intelligence:** Enabling the use of `TOTALYTD` and `SAMEPERIODLASTYEAR`.
* **Accuracy:** Ensuring YoY and Monthly trend comparisons are synchronized and accurate.

---

## 📊 DAX Calculations
Some of the core measures used in this dashboard:
* **Current Year Casualties:**
  `CY Casualties = TOTALYTD(SUM(Data[Number_of_Casualties]), 'Calendar'[Date])`
* **Year-over-Year Growth:**
  `YoY Growth = DIVIDE([CY Casualties] - [PY Casualties], [PY Casualties])`

---

## 💡 Key Business Insights
* **Infrastructure Alert:** **Single Carriageway** roads account for approximately **50% of all casualties**. This indicates a high-priority area for infrastructure investment or safety enforcement.
* **Positive Trends:**
    * **Total Casualties:** Decreased by **11.9%** (195.7K total).
    * **Fatalities:** Saw a significant drop of **33.3%** (2.9K total).
* **Urban vs. Rural:** **61.95%** of accidents occur in Urban areas, while the majority of accidents (**73.84%**) happen during daylight hours.

---

## 👥 Stakeholders
* Ministry of Transport & Road Transport Department.
* Police Force & Emergency Services.
* Road Safety Corps & Transport Operators.
* General Public and Media.

