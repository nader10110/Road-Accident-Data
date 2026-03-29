# 🚦 Road Accident Analysis Dashboard (2021–2022)

> A Power BI dashboard built to surface critical road safety insights for government agencies, emergency services, and transport operators — enabling data-driven decisions that can save lives.

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiMDQzOTViNDEtODQzZS00OTE0LTg5MzQtNDNiNTAxYWVlOWE5IiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen)]()
[![Year](https://img.shields.io/badge/Data-2021--2022-blue)]()

---

## 📌 Project Overview

Road accidents are a public health crisis. This dashboard was commissioned to give key stakeholders — from the Ministry of Transport to the general public — a single source of truth for UK road accident data across 2021 and 2022. By combining year-over-year (YoY) comparisons, severity breakdowns, geographic mapping, and road/vehicle analysis, the dashboard transforms raw accident records into actionable intelligence.

**[👉 View Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMDQzOTViNDEtODQzZS00OTE0LTg5MzQtNDNiNTAxYWVlOWE5IiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9)**

---

## 🎯 Business Problem

> *"We have data. But we don't have answers."*

Transport authorities needed clarity on questions like:
- Are roads getting safer year over year?
- Where are accidents most concentrated geographically?
- Which road types and vehicle categories account for the most casualties?
- Does time of day or lighting affect accident severity?

This dashboard answers all of the above — interactively, visually, and at a glance.

---

## 👥 Stakeholders

| Stakeholder | Primary Use Case |
|---|---|
| Ministry of Transport | Policy-level overview & YoY trends |
| Road Transport Department | Infrastructure planning & hotspot identification |
| Police Force | Resource allocation & patrol prioritisation |
| Emergency Services | Response readiness & high-risk zone mapping |
| Road Safety Corps | Safety campaign targeting |
| Transport Operators | Fleet and route risk assessment |
| Traffic Management Agencies | Signal & road design decisions |
| Media & Public | Transparency and awareness |

---

## 📊 Dashboard Features & KPIs

### 🔴 Primary KPIs

| Metric | 2022 Value | YoY Change |
|---|---|---|
| Total Casualties (CY) | **195.7K** | ▼ 11.9% |
| Total Accidents (CY) | **144.4K** | ▼ 11.7% |
| Fatal Casualties | **2.9K** | ▼ 33.3% |
| Serious Casualties | **27.0K** | ▼ 16.2% |
| Slight Casualties | **165.8K** | ▼ 10.6% |

> All KPIs are positive — 2022 was a safer year across every severity category compared to 2021.

### 🟡 Secondary KPIs — Casualties by Vehicle Type (2022)

| Vehicle | Casualties |
|---|---|
| 🚗 Car | 155,804 |
| 🚐 Van | 15,905 |
| 🏍️ Bike | 15,610 |
| 🚌 Bus | 6,573 |
| 🚜 Agricultural | 399 |
| ❓ Other | 1,446 |

### 📈 Visual Components

| Visual | Purpose |
|---|---|
| KPI Cards (5x) | Snapshot of current year performance vs previous year |
| Area Chart | Monthly trend: CY vs PY casualties comparison |
| Bar Chart | Casualties by road type (Single vs Dual carriageway, etc.) |
| Donut Chart | Urban vs Rural split |
| Donut Chart | Day vs Night (light conditions) |
| Map Chart | Casualties by geographic location (Local Authority) |
| Icon + Number | Vehicle type casualty breakdown |

---

## 🔍 Key Insights

### 1. Single Carriageway — The Critical Risk Factor
More than **50% of all casualties** (≈145K) occurred on single carriageway roads. This is the most actionable insight in the dataset:

> *"Over half of all casualties occur on roads with opposing traffic sharing a single lane — indicating an urgent need for infrastructure review, speed enforcement, or road separation measures in high-risk corridors."*

### 2. Urban Areas Dominate Casualty Volume
**61.95% of casualties** occur in urban areas vs 38.05% in rural. Urban density = more exposure. However, rural accidents may carry higher per-incident severity due to speed.

### 3. Daytime Risk is Real
**73.84% of casualties** happen during the day — not because night is safer per se, but because daytime has far more traffic volume. Dark conditions represent a concentrated risk: higher severity per incident when they occur.

### 4. Cars Account for ~80% of All Casualties
With 155,804 casualties, car-related incidents dwarf all other vehicle types — reflecting road dominance, but also indicating where safety measures (speed cameras, seat belt enforcement, lane discipline) will have the greatest ROI.

### 5. All Metrics Improved YoY
Fatal casualties dropped the most dramatically at **-33.3%**, suggesting improvements in emergency response times, vehicle safety features, or traffic enforcement specifically at the severe end.

---

## 🛠️ Technical Architecture

### Data Pipeline

```
Raw CSV Data
    ↓
Power Query (M Language)
    - Data type corrections
    - Replace "fetal" → "fatal" (Accident_Severity column)
    - Remove unused columns (Junction_Control, Junction_Detail)
    - Group Vehicle_Type into: Car, Van, Bike, Bus, Agricultural, Other
    - Group Light_Conditions into: Day / Dark
    ↓
Data Model
    ↓
DAX Measures
    ↓
Report Layer (Visualisations)
```

### Data Model

```
Calendar (Date Table)  ──────────  Data (Fact Table)
   [Date]              1:*         [Accident Date]
   [Year]
   [Month]
   [Month Number]
```

> A dedicated Calendar table is required for Power BI's Time Intelligence functions to work correctly. Without it, YoY and YTD calculations fail or produce incorrect results.

**Why the Calendar table relationship matters:**
- Powers TOTALYTD, SAMEPERIODLASTYEAR, and all YoY calculations
- Allows filtering by Year/Month to correctly propagate to fact data
- Enables reliable Monthly Trend chart ordering via Month Number

---

## 🧮 DAX Measures Reference

### Casualties

```dax
-- Current Year (Year-to-Date)
CY Casualties = 
    TOTALYTD(SUM(Data[Number_of_Casualties]), 'Calendar'[Date])

-- Previous Year (same period)
PY Casualties = 
    CALCULATE(
        SUM(Data[Number_of_Casualties]),
        SAMEPERIODLASTYEAR('Calendar'[Date])
    )

-- Year-over-Year Growth Rate
YoY Growth = 
    DIVIDE([CY Casualties] - [PY Casualties], [PY Casualties])
```

### Accidents

```dax
CY Accident = 
    TOTALYTD(COUNT(Data[Accident_Index]), 'Calendar'[Date])

PY Accident = 
    CALCULATE(
        COUNT(Data[Accident_Index]),
        SAMEPERIODLASTYEAR('Calendar'[Date])
    )

YOY Accident = 
    DIVIDE([CY Accident] - [PY Accident], [PY Accident])
```

---

## 🧹 Data Cleaning Steps

| Issue | Action |
|---|---|
| `Accident_Severity` contained "fetal" (typo) | Replace Value → "fatal" |
| Unused columns (Junction_Control, Junction_Detail) | Removed in Power Query |
| Vehicle_Type had 10–15 granular categories | Grouped into 6 logical categories (Car, Van, Bike, Bus, Agricultural, Other) |
| Light_Conditions was fragmented | Grouped into Day / Dark |
| Monthly chart sort order incorrect | Added Month Number column → Sort By Column in data model |

---

## 📁 Dataset Fields

| Column | Description |
|---|---|
| `Accident_Index` | Unique accident identifier |
| `Accident_Date` | Date of accident |
| `Day_of_Week` | Day the accident occurred |
| `Accident_Severity` | Fatal / Serious / Slight |
| `Number_of_Casualties` | Human casualty count |
| `Number_of_Vehicles` | Vehicles involved |
| `Road_Type` | Single carriageway, Dual carriageway, etc. |
| `Urban_or_Rural_Area` | Urban / Rural classification |
| `Light_Conditions` | Daylight / Dark |
| `Weather_Conditions` | Dry, Rain, Snow, etc. |
| `Road_Surface_Conditions` | Dry, Wet, Snow/Ice |
| `Vehicle_Type` | Car, Bike, Van, Bus, etc. |
| `Latitude` / `Longitude` | Accident coordinates |
| `Local_Authority_(District)` | Geographic district |

---

## 💡 Lessons Learned

- **Calendar tables are non-negotiable** for any Power BI project requiring time intelligence. `CALENDARAUTO()` and `CALENDAR(start, end)` are both valid; explicit `CALENDAR(MIN(), MAX())` gives more control.
- **Accidents ≠ Casualties**: Accidents measure *frequency*, casualties measure *severity*. Both together give a complete risk picture.
- **Data cleaning before modelling** — even a single typo ("fetal" vs "fatal") would have silently split a KPI card into two categories.
- **Sort by Column** solves chronological chart ordering when month names are text strings.

---

## 🔗 Resources

- [Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMDQzOTViNDEtODQzZS00OTE0LTg5MzQtNDNiNTAxYWVlOWE5IiwidCI6IjJiYjZlNWJjLWMxMDktNDdmYi05NDMzLWMxYzZmNGZhMzNmZiIsImMiOjl9)
- [UK Road Safety Data — GOV.UK](https://www.data.gov.uk/dataset/road-accidents-safety-data)
- [Power BI Time Intelligence Reference](https://learn.microsoft.com/en-us/dax/time-intelligence-functions-dax)

---

*Built with Power BI Desktop · DAX · Power Query (M)*
