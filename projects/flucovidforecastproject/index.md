---
title: "Forecasting 2026 Flu & COVID-19 ABC Test Kit Demand (QuidelOrtho Sofia)"
toc: true
toc_label: "On this page"
toc_sticky: true
---

**Course:** OM 621 — California State University San Marcos (MS Business Analytics)  

---

## Overview
This project estimates 2026 demand for QuidelOrtho’s Sofia **ABC test kits** (single-swab combined influenza and COVID-19 testing) by pairing historical hospital admission trends with U.S. Census demographic context and market-share assumptions. The goal is to support inventory, capacity, and early-warning planning rather than to claim that demographic shifts directly cause hospitalization changes.

---

### Guiding Questions
1. How do weekly COVID-19 and influenza hospital admissions vary over time, and when do notable peaks occur?
2. What seasonal patterns appear in each series?
3. What do 2026 forecasts indicate, and what assumptions or data gaps limit interpretation?
4. How does applying estimated state market share translate admission forecasts into kit volume?
5. How do U.S. population trends vary across regions, race categories, and age groups?

---

## Data Sources
- **Hospital Admissions (2021–2025):** Weekly state-level CDC NHSN confirmed admissions via Delphi Epidata / COVIDcast (`covidcast-nhsn-confirmed_admissions_covid_ew-202101-to-202553.csv`, `covidcast-nhsn-confirmed_admissions_flu_ew-202101-to-202553.csv`).
- **Demographics (2020–2025):** U.S. Census Bureau state population estimates (`sc-est2025-alldata6.csv`), mapped to standardized `geo_value` codes and readable region, division, sex, origin, and race labels.
- **Market Share:** Estimated QuidelOrtho market-share file (`marketshare_QO.csv`) used to convert forecasted admissions into kit demand.

---

## Repository Structure
```text
├── data/
│   ├── covidcast-nhsn-confirmed_admissions_covid_ew-202101-to-202553.csv
│   ├── covidcast-nhsn-confirmed_admissions_flu_ew-202101-to-202553.csv
│   ├── sc-est2025-alldata6.csv
│   └── marketshare_QO.csv
├── Notebook/
│   └── covidfluforecast.ipynb
├── pbix/
│   └── COVID_Flu_Dashboard.pbix
├── plots/        # Contains outputs needed for final presentation
├── Presentation/
│   └── COVID & Flu Forecast Project.pptx
└── README.md
```

---

## Storytelling with Data
A core focus of this project was moving beyond raw forecasts and statistical output to **communicate insights clearly for decision-makers**. Instead of presenting disconnected charts, the analysis, presentation deck, and Power BI dashboard were built around a deliberate narrative arc:

- **Context → Conflict → Action:**
  - *Context:* Established historical admission baselines (2021–2025) alongside U.S. Census demographic context so stakeholders understand the scale of the market.
  - *Conflict:* Contrasted the fading COVID-19 surge against the rebounding, sharply seasonal flu wave—highlighting the operational risk of stocking evenly across the year when ~50% of demand hits in a three-month window.
  - *Action:* Closed with a single, memorable decision rule (the **3-week consecutive rise trigger**) tied directly to raw-material purchasing, line allocation, and safety stock build.
- **Reducing Cognitive Load:** Used `plotnine` and Power BI with quarterly-spaced date axes, clean visual hierarchies, and focused color coding to separate historical actuals from 2026 forecasts—allowing non-technical audiences to spot peaks, troughs, and inflection points at a glance.
- **Translating Metrics into Business Language:** Converted abstract epidemiological counts (weekly confirmed hospital admissions) into concrete commercial units (**ABC test kits by region and month**) so leadership and operations teams can act directly on the numbers.
- **Interactive Exploration:** Paired the static presentation deck with a Power BI dashboard, letting stakeholders slice 2026 demand by region, timeframe, and disease trajectory to pressure-test inventory plans.

---

## Methodology
**Workflow & Data Cleaning**
- **Schema & Key Alignment:** Mapped Census state names to lowercase geo_value codes (al–wy, dc) and decoded categorical fields (REGION, DIVISION, SEX, ORIGIN, RACE).
- **Epidemiological Week Parsing:** Split time_value (YYYYWW) into year and week_num, derived week-start dates (including 53-week handling for 2025), and dropped empty stderr and sample_size columns.
- **Territory & Missing-Data Handling:** Excluded non-Census territory codes present in the admission extracts (as, mp, ma, vi, gu) and addressed reporting gaps in 2024 for mn and wv using grouped forward fill (ffill) prior to time-series modeling.
- **Exploratory Visualization:** Aggregated weekly totals and plotted quarterly-spaced plotnine trend lines to inspect seasonality and multi-year direction.
- **Forecasting & Reporting:** Modeled seasonal patterns with recent-period weighting (exponential smoothing / time-series tooling in statsmodels) and paired results with a Power BI dashboard demo.

---

## Key Findings (2026 Planning)
- **COVID-19:** Shifted from pandemic peaks (~150K/week in early 2022) to a downward-trending two-wave annual pattern; 2026 is projected to stay under ~10K/week with a mid-year low (~1K–2K) and a late-year rise (~9K).
- **Influenza:** Rebounded into a single winter wave (peaking around ~54K in 2024/25 and climbing ~41K by year-end 2025); 2026 projects a summer low (~1K) followed by a steep climb from October toward ~44K by year-end.
- **Estimated Kit Volume:** ~126K total ABC kits for QuidelOrtho in 2026, with roughly half required from November to January and the South representing the largest share (~36% of volume; summer lows around ~2K kits/month).
- **Operational Signal:** Track 3 consecutive weeks of rising COVID-19 admissions (typically late June or early July) as an early warning to procure raw materials, add ABC production lines, and build safety stock before the winter surge.

---

## Limitations & Assumptions
- **Market Share Assumptions:** While historical COVID-19 and influenza admission data come from the CDC (via NHSN / Delphi Epidata), translating those trends into kit demand relies on assumptions about the organization's market share (`marketshare_QO.csv`) and hospital-to-kit conversion logic.
- **Forward-Fill Bias:** Grouped forward fill preserves series continuity during 2024 reporting gaps in Minnesota and West Virginia but assumes flat admissions across missing weeks, which can dampen peaks or troughs.
- **Granularity & Causality:** Merging annual Census estimates with weekly admission counts provides context rather than causal proof; non-reporting territories are excluded from merged state views.

---

## Explore the Analysis
* [View the Repository](https://github.com/EliseWallace/om-621-covid-flu-project)
* [Return to Projects](../)