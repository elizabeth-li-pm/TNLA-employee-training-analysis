# TNLA Employee Training Outcomes Analysis

**Simon Business School — Analytics Design & Application | Fall 2025 | Team D5**  
🏆 Class competition winner

## Overview

Analyzed 200-employee training dataset for Terra Nova Learning Academy (TNLA) to identify why some employees succeed in training while others do not. Delivered segment-specific recommendations to improve completion rates and learning gains across the organization.

## Methods

- **PCA (Principal Component Analysis)** — identified 4 motivation themes from 12 Likert-scale survey items
- **K-means clustering** — grouped employees into 3 distinct learner segments
- **OLS Regression** — modeled learning gain and completion rate across segments, job roles, course types, and delivery modalities
- **Tableau** — built interactive dashboard to visualize segment performance

## Key Findings

| Segment | Size | Completion Rate | Avg Learning Gain |
|---|---|---|---|
| Urgent Learners | 29% (n=58) | ~90% | +8 pts |
| Uninvested Course-Takers | 32% (n=64) | ~80% | Low / negative in online formats |
| Busy Learners | 39% (n=77) | ~74% | Negative overall |

**Primary recommendation:** Prioritize Busy Learners — largest segment, weakest outcomes, biggest lever for system-wide improvement. Key actions: protected time blocks, shorter structured sessions, higher-challenge content.

## Files

| File | Description |
|---|---|
| `TNLA_Employee_Training_Outcomes_Report.pdf` | Full analytical report with methodology and recommendations |
| `presentation_working_version_2.pdf` | Slide deck presented to class |
| `Final_Dashboard.twbx` | Tableau workbook (open with Tableau Desktop or Public) |

## Dashboard

[![View on Tableau Public](https://img.shields.io/badge/Tableau-View%20Dashboard-E97627?style=flat&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/elizabeth.li5547/vizzes)

## Tools Used

`Tableau` `Python (statsmodels)` `OLS Regression` `PCA` `Excel`
