# 🚦 Road Accident Performance Analysis (2021-2022)
> **Transforming raw accident data into life-saving insights through advanced Power BI analytics.**

---

## 📖 1. The Narrative (Project Overview)
Road safety is a critical public concern. For government agencies and transport departments, understanding where, when, and why accidents happen is the first step toward saving lives.

**The Mission:** To build a comprehensive "Decision Support System" that compares Current Year (2022) performance against the Previous Year (2021), identifying trends, high-risk road types, and the human cost of traffic incidents.

---

## 🛠️ 2. Data Strategy & Architecture
I didn't just visualize data; I built a robust **Star Schema** to power accurate Time Intelligence.

* **Data Cleaning:** Standardized inconsistent labels (e.g., fixing `fetal` to `fatal`) and removed redundant noise.
* **The Power of a Calendar Table:** I created a dedicated `Calendar_Table` linked to the fact data to enable complex **DAX Time Intelligence**. Without this, accurate **YoY (Year-over-Year)** and **YTD (Year-to-Date)** comparisons would be impossible.
* **Feature Engineering:** * **Vehicle Grouping:** Consolidated over 15 vehicle types into clear categories (e.g., all motorcycle variants into **"BIKE"**) for better readability.
    * **Light Conditions:** Grouped various sub-categories into a unified **"Dark"** segment to analyze nighttime risks.

---

## 🖥️ 3. The Solution: Road Safety Command Center
This interactive dashboard provides a 360-degree view of safety metrics across the UK.

<img width="1166" height="651" alt="dashboard" src="https://github.com/user-attachments/assets/2cf0c14f-4647-47f7-8aa2-b8cd88c298fc" />

---

## 🔍 4. Key Performance Indicators (The Insights)
Based on the **2022 (Current Year)** performance analysis:

* **Human Impact:** Total Casualties reached **195.7K**, showing a positive **-11.9% YoY decrease**.
* **Incident Frequency:** Total Accidents stood at **144.4K**, dropping by **-11.7% YoY**.
* **Severity Breakdown:**
    * **Fatal:** 2.9K (Impressive **-33.3% reduction**).
    * **Serious:** 27.0K (**-16.2% decrease**).
    * **Slight:** 165.8K (**-10.6% decrease**).
* **The "Single Carriageway" Risk:** Over **50% of casualties (145K)** occur on single carriageways.
* **Environmental Factors:** **73.84%** of accidents occur during the **Day**, while **61.95%** happen in **Urban** areas.

---

## 💡 5. Strategic Recommendations (Consultant's View)
1.  **Infrastructure Overhaul:** Since **~50%** of casualties are on **Single Carriageways**, the Ministry of Transport should prioritize converting high-traffic single lanes into dual carriageways to reduce head-on collision risks.
2.  **Urban Enforcement:** With **61.95%** of accidents in urban zones, I recommend increasing police presence and traffic cameras in city centers.
3.  **Vulnerable Road Users:** Analyze the **15.6K bike casualties** to implement safer bike lanes, as they represent a significant portion of non-car incidents.
4.  **Targeted Safety Campaigns:** Focus on the **September-November peak** identified in the Monthly Trend to launch national awareness campaigns before winter sets in.

---

## 🔧 6. Technical Deep-Dive (DAX Formulas)
I used advanced DAX to ensure the dashboard reflects "Moving" time windows:
* **CY Casualties:** `TOTALYTD(SUM(Data[Number_of_Casualties]), 'Calendar'[Date])`
* **PY Casualties:** `CALCULATE(SUM(Data[Number_of_Casualties]), SAMEPERIODLASTYEAR('Calendar'[Date]))`
* **YoY Growth:** `DIVIDE([CY Casualties] - [PY Casualties], [PY Casualties])`

---

## 👥 7. Key Stakeholders
* Ministry of Transport & Police Force.
* Emergency Services & Road Safety Corps.
* Public & Media for awareness.

---

### 🤝 Let's Make Roads Safer with Data
I bridge the gap between "Number of Accidents" (Frequency) and "Number of Casualties" (Impact) to provide a complete vision.
