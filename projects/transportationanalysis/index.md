---
title: "Transportation Cost Estimation and Forecasting"
toc: true
toc_label: "On this page"
toc_sticky: true
---

## Project Overview

This repository contains and documents an end-to-end visual analytics project, focused on **transportation cost estimation and forecasting**. 
Across multiple divisions, internal and external shipments move via global third-party logistics (3PL) providers across modes such as air, ocean container, truckload, and parcel. Because carrier invoices often arrive ***weeks to months after shipment***, finance and supply chain teams face budgeting uncertainty and difficulty attributing costs accurately by division and period. 

---

## Repository Structure
```text
.
├── README.md
├── assets/        # Contains picture of preliminary storyboard, used as reference for this README file.
├── data/          # Contains raw datasets used for notebooks and PowerBI dashboards
├── notebook/      # Contains the python notebook used for exploratory and explanatory data analysis
├── plots/         # Contains the outputs for the visualization plots created for exploratory and explanatory data analysis
└── powerbi/       # Contains the PowerBI dashboard which was created
```
---

## Part 1: Storytelling with Data (Assignment 1)

Before writing a single line of code or building a chart, we start with the concept of **storytelling with data** by turning an operation billing lag into a clear, human-centered narrative that aligns stakeholders around why the problem matters and how analytics will solve it.

The story starts who ***who*** is in the room and ***what*** is at stake. As a consultant advising the Director of Supply Chain at a prominent local company, the primary objective is to bring visibility and predictability to transportation costs disrupted by multi-week to multi-month carrier invoicing delays. The audience extends beyond the director alone to include consulting leadership overseeing project scoping and quality, the director's direct reports (such as analysts, data engineers, and senior program managers), as well finance or divisional stakeholders whose budgets absorb delayed transportation charges. **How** we bridge that gap is by combining structured discovery with empirical analysis, intentionally accounting not just for modeling, but also for follow-up interview, iterative data requests, and data cleansing.

To make that narrative land, getting to know the audience is treated as an active step, rather than an assumption. Practically, this looks like: 
1. Talking with the Director about budget cycles and division rollups while sitting down with analysts and data engineers to learn how shipping dates, invoice dates, site codes, and currency adjustments behave in practice;
2. Keeping consulting leadership in the loop on scope and risks;
3. Validating metric definitions early so numbers mean the same thing to operations and finance.

From there, the narrative translates into a staged data request, designed to answer the core business questions. The engagement requires shipment and billing timestamps (shipping date and invoice date), organizational and geographic identifiers (division, manufacturing site, origin, destination, region), and logistics and financial attributes (transportation mode, internal vs. external order types, and USD-adjusted invoice amount). Rather than asking for everything at once, these features are organized into **must-have** and **good-to-have** tiers and explanatory or exploratory groups so core delay and spend analysis can begin right away, while secondary variables are layered in later.

All of this context comes together in the **3-Minute Story**, a concise spoken pitch built to move stakeholders from problem awareness to action in three minutes or less:

*Begin with the **Who** and the operational reality: the local company's Director of Supply Chain, supporting analysts/engineers, and consulting leadership confronting multi-week to multi-month delays between when freight moves and when carrier invoices arrive. Build the **What** around financial tension: when invoices lag behind shipments across air, ocean, truck, and parcel lanes, monthly accruals and divisional budgets rely on guesswork rather than evidence. Close with the **How**: by measuring invoice delay distributions, surfacing seasonal and mode-level cost trends, and establishing a repeatable estimation and forecasting workflow, the team can close visibility gaps and budget with confidence.*

To carry that 3-minute narrative into a visual presentation, the **Storyboard** follows a simple progression: set up the invoicing lag problem and big idea, show where volume and spend sit across sites, regions, and modes, dig into how long invoices take to arrive and how costs move over time, and land on what a useful forecast and working solution look like. One adjustment from feedback that really stuck with me is leaning harder into **trends over time** rather than relying mostly on static comparison bars—because the heart of this problem is timing and lag, how delay and spend shift over time has to carry a big share of the visual story.

![Assignment 1 Storyboard](/assets/img/Storyboard.jpeg)

Ultimately, the story defines **success** in practical, measurable terms: supply chain and finance leaders can see where invoice delays and cost swings are happening, make realistic estimates and forecasts for upcoming periods rather than flying blind, and back those numbers up with clear definitions and cleaner data habits going forward.

---

## Part 2: Downstream Analytical and Dashboard Deliverables (Assignment 2 and 3)

Once the context and narrative were established in Assignment 1, the project moved into data exploration and interactive reporting:

* **Assignment 2 (`notebooks/assignment_2.ipynb`):**
  * Evaluates dataset alignment with Assignment 1 expectations, anticipated data challenges (such as date parsing, missing/unknown values, and skew/outliers), and mitigation strategies.
  * Uses `plotnine` (grammar of graphics) in Python to examine task counts by manufacturing site and region, most-used modes, `delay` (`invoice_date` minus `shipping_date` after datetime conversion) across regions, sites, and modes, delay vs. `usda_invoice_amount`, and invoice time series via resampling/grouping and small multiples.
  * Produces **"before" and "after" visuals** for Questions 2–5 with class-aligned refinements and saves refined figures to `plots/`.
* **Assignment 3 (Power BI Dashboard):** Built from `tr_data_22_24`, `division_data`, `site_data`, and a manual mode mapping table (with Power Query/DAX transformations such as `invoice_delay`, `Year Month`, and handling `NA` as `"Unknown"`), structured across four tabs:
  * **Overview:** Total transportation costs by mode and region (`AMER`, `APAC`, `EMEA`), average invoice delay (days) by manufacturing site, total transportation costs by site, and a shipping year filter.
  * **Delay Analysis:** Average invoice delay (days) by mode, small-multiple delay distributions by mode, and slicers for manufacturing site, division, and shipping year.
  * **Forecast:** Historical transportation cost trend with a 2025 forecast (actuals vs. forecast) and filters for division, manufacturing site, and transportation mode.
  * **Data, Terms, and Definitions:** Project overview, data sources and manual mapping maintenance notes, Power Query/DAX summary, glossary of key terms, and contact details.

---

## Explore the Analysis
* [View the Repository](https://github.com/EliseWallace/om-621-assignments)
* [Return to Projects](../)

