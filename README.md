# 🧭 30-Day Readmission Risk

> **Sector:** Healthcare | **Tools:** SQL · Tableau | **Phase:** 3

**A hospital is paying financial penalties for 30-day readmissions it could have prevented. Two years of discharge data exists but no one has structured it to identify which patients are most likely to return — before they do.**

---

## Business Problem

A 400-bed hospital faces insurer penalties for readmission rates above a defined threshold. The clinical informatics team has two years of discharge data but lacks the analysis to identify which patient populations are most at risk of returning, at what point in the post-discharge window, and whether current protocols are systematically underserving specific groups.

## Key Questions

1. Which demographic groups have the highest 30-day readmission rates?
2. Is readmission risk concentrated in specific discharge destinations?
3. Are patients who receive follow-up calls readmitted at lower rates?
4. What is the annual financial cost of preventable readmissions at current rates?
5. Which combination of patient characteristics most strongly predicts readmission risk above 30%?

## Dataset

Simulated hospital discharge data modeled on CMS Hospital Readmissions Reduction Program public dataset structure and CIHI discharge abstract database.
- ~12,000 discharge records · 24 months · 15 patient and care variables
- File: `data/hospital_discharge_simulated.csv`
- ⚠️ *Clearly labeled as simulated throughout*

## Methodology

1. `sql/01_30_day_window.sql` — Flag all readmissions occurring within 30 days of prior discharge
2. `sql/02_demographic_breakdown.sql` — Readmission rate by age band, primary diagnosis, insurance type
3. `sql/03_discharge_destination.sql` — Readmission rate by discharge destination (home, rehab, LTC)
4. `sql/04_followup_impact.sql` — Compare readmission rate for patients with vs. without follow-up call
5. Tableau dashboard — Readmission overview, demographic risk breakdown, discharge destination analysis

## Key Findings

*(To be updated when built)*

## Dashboard Preview

![Readmission Overview](assets/01_overview.png)
![Demographic Risk Breakdown](assets/02_demographics.png)

## Folder Guide

| Folder | Contents |
|---|---|
| `/data` | Simulated discharge records CSV |
| `/sql` | 30-day window, demographic, and follow-up impact queries |
| `/dashboard` | Tableau workbook (.twbx) + PDF export |
| `/assets` | Dashboard screenshots |

## Insight Summary

Readmission risk is not evenly distributed — it is concentrated in patients over 65 discharged home without confirmed follow-up, in three specific diagnosis categories, and the current follow-up protocol is reaching less than half of them.

---
*Part of a 20-project data analytics portfolio. [View all projects →](https://github.com/YOUR_USERNAME)*
