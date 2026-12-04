# 🏥 Hospital Emergency Room Analysis — Excel, Power Query, Power Pivot & Python

An end-to-end analytics project that turns raw hospital emergency room records into an interactive Excel dashboard. The data is cleaned with **Python (pandas)**, modelled with **Power Query + Power Pivot**, and reported through **DAX measures, pivot tables, pivot charts and KPIs**.

---

## 📌 Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Objectives](#-business-objectives)
3. [Tools & Technologies](#-tools--technologies)
4. [Repository Structure](#-repository-structure)
5. [Dataset Description](#-dataset-description)
6. [Workflow](#-workflow)
7. [Data Cleaning (Python)](#1-data-cleaning--python-pandas)
8. [Data Modelling (Power Query & Power Pivot)](#2-data-modelling--power-query--power-pivot)
9. [Measures & KPIs](#3-measures--kpis)
10. [Dashboard](#4-dashboard)
11. [Key Insights](#-key-insights)
12. [Recommendations](#-recommendations)
13. [Limitations & Future Scope](#-limitations--future-scope)
14. [How to Use](#-how-to-use)
15. [Author](#-author)

---

## 📖 Project Overview

Emergency rooms must balance speed, capacity and patient experience. This project analyses **9,216 ER visits** recorded between **1 April 2023 and 30 October 2024** to answer how many patients the ER sees, how long they wait, how many are admitted, who they are, and how satisfied they are.

The final deliverable is a one-page **Hospital Emergency Room Dashboard** with a **Year** and **Month** slicer, so that any period can be reviewed in a single click.

## 🎯 Business Objectives

- Track **patient volume** across months and years.
- Monitor **average wait time** and the share of patients who are **delayed** (wait time above 30 minutes).
- Measure **patient satisfaction** and understand how well it is captured.
- Understand the **patient mix**: gender, age group, race and referring department.
- Report the **admission rate** (Admitted vs Not Admitted).

## 🛠 Tools & Technologies

| Tool | Purpose |
|---|---|
| **Python (pandas, NumPy)** | Data cleaning and preparation (Jupyter Notebook) |
| **Microsoft Excel** | Reporting and dashboard |
| **Power Query** | Data import and Calendar table creation |
| **Power Pivot (Data Model)** | Relationships and DAX measures |
| **PivotTables / PivotCharts / Slicers** | Analysis and interactivity |

## 📁 Repository Structure

```
Hospital-ER-Analysis/
│
├── Hospital_Emergency_Room_Data.csv     # Raw data
├── data_cleaning.ipynb                  # Python data-cleaning notebook
├── Cleaned_Hospital_Data.csv            # Cleaned data (model input)
├── hospital_Patient_Analysis.xlsx       # Excel model, pivots and dashboard
├── Dashboard_screenshort.png            # Dashboard preview
├── Hospital_ER_Analysis_Presentation.pptx
└── README.md
```

## 🗂 Dataset Description

- **Rows:** 9,216 patient visits
- **Period:** 01 Apr 2023 – 30 Oct 2024
- **Grain:** one row per patient visit (`Patient Id` is unique)

| Column (cleaned file) | Description |
|---|---|
| Patient Id | Unique patient identifier |
| Patient Admission Date | Date of the ER visit |
| Patient Gender | Male / Female |
| Patient Age | Age in years (1–79) |
| Patient Race | Self-reported race / ethnicity |
| Department Referral | Department the patient was referred to (or none) |
| Patient Admission Flag | Admitted / Not Admitted |
| Patient Satisfaction Score | Survey score from 0 to 10 (optional for patients) |
| Patient Waittime | Wait time in minutes (10–60) |
| Patient Name | Initial + last name (created during cleaning) |

## 🔄 Workflow

```
Raw CSV ──► Python (pandas) ──► Cleaned CSV ──► Excel (Power Query) ──► Calendar Table
                                                         │
                                                         ▼
                      Dashboard ◄── Pivot Tables & Charts ◄── Power Pivot Model + DAX Measures
```

### 1. Data Cleaning — Python (pandas)

Performed in `data_cleaning.ipynb`:

| Step | Action |
|---|---|
| Inspection | `info()`, `shape`, null-percentage check per column |
| Missing values | Blank **Department Referral** values labelled as *no referral*; blank **Satisfaction Score** values kept as empty (a missing survey is not a score of zero) |
| Date formatting | Time portion removed from `Patient Admission Date`; converted to `datetime` using the `%d-%m-%Y` format |
| Gender standardisation | `M`, `F`, `Male`, `Female` (and malformed variants) mapped to **Male / Female** |
| Text consistency | Department label casing fixed |
| Duplicates | Duplicate rows and duplicate `Patient Id` values checked — **none found**; a duplicated column (`Patient Admission Flag.1`) was dropped |
| Feature creation | `Patient Name` created from first initial + last name; the two source columns dropped |
| Data types | Admission flag converted from `TRUE/FALSE` to readable **Admitted / Not Admitted** labels |
| Export | Saved as `Cleaned_Hospital_Data.csv` |

### 2. Data Modelling — Power Query & Power Pivot

1. Imported `Cleaned_Hospital_Data.csv` into Excel and loaded it to the **Data Model**.
2. In Power Query (*Transform*), created a **Calendar Table** (`Celender_Table`) with Date, Year, Month and related columns.
3. In **Power Pivot**, created a relationship: `Celender_Table[Date]` → `Hospital Emergency Room Data[Patient Admission Date]` (one-to-many).
4. Added helper columns and measures for reporting.

```
 ┌──────────────────────┐   1        *   ┌───────────────────────────────┐
 │    Celender_Table    │───────────────►│  Hospital Emergency Room Data │
 │  Date, Year, Month   │                │  (fact table, 9,216 rows)     │
 └──────────────────────┘                └───────────────────────────────┘
```

### 3. Measures & KPIs

| KPI / Field | Logic |
|---|---|
| **No. of Patients** | Distinct count of `Patient Id` |
| **Average Wait Time** | Average of `Patient Waittime` (minutes) |
| **Patient Satisfaction Score** | Average of `Patient Satisfaction Score` (blanks ignored) |
| **Patient Attend Status** | *Delay* when wait time > 30 min, otherwise *Ontime* |
| **Age Group** | 10-year bands: 01-09, 10-19 … 70-79 |
| **Admission %** | Patients per admission status ÷ total patients |

Equivalent DAX logic (for reference):

```DAX
No. of Patients  = DISTINCTCOUNT ( 'Hospital Emergency Room Data'[Patient Id] )
Avg Wait Time    = AVERAGE ( 'Hospital Emergency Room Data'[Patient Waittime] )
Avg Satisfaction = AVERAGE ( 'Hospital Emergency Room Data'[Patient Satisfaction Score] )
```

### 4. Dashboard

![Dashboard](Dashboard_screenshort.png)

The dashboard contains:

- **KPI cards:** No. of Patients, Average Wait Time, Patient Satisfaction Score (with daily sparkline trends)
- **Patient Attend Status** (Delay vs On-time)
- **Gender-wise Patient** distribution
- **Admission Status** table with percentages
- **Patients by Age Group**
- **Patients by Department Referred**
- **Year and Month slicers** that filter every visual

> Screenshot shows the view for **August** across 2023 and 2024.

## 🔍 Key Insights

**Overall (Apr 2023 – Oct 2024)**

| Metric | Value |
|---|---|
| Total patients | **9,216** |
| Average wait time | **35.3 minutes** (range 10–60) |
| Patients waiting > 30 min (*Delay*) | **59.3%** |
| Admission rate | **50.0%** (4,612 admitted) |
| Average satisfaction | **4.99 / 10** |
| Satisfaction survey response rate | **27.3%** (only 2,517 of 9,216 visits) |

1. **Volume is steady.** Monthly visits stay between roughly 430 and 530, with the peak in **August 2024 (530)** and the lowest month **February 2024 (431)**.
2. **Waiting is the main pain point.** Nearly **6 in 10 patients wait longer than 30 minutes**. The delayed share rose from **58.0% in 2023 to 60.5% in 2024**, with **February 2024 the worst month (65.7% delayed, 36.7 min average)**.
3. **Satisfaction is only moderate** at about 5 out of 10, and scores are spread almost evenly from 0 to 10 — patient experiences are highly mixed.
4. **Survey coverage is very low.** Over 72% of visits have no satisfaction score, so the KPI should be read with caution.
5. **Most patients have no referral.** About **58.6%** are not referred to any department; **General Practice (20%)** and **Orthopedics (10.8%)** are the main referral destinations.
6. **Demographics are balanced.** Gender split is 51.3% male / 48.7% female, and age groups are evenly distributed (11–13% each). The **largest race group is White (27.9%)**, followed by African American (21.2%).
7. **Delay rates are highest for Neurology (64.8%), Gastroenterology (63.5%) and Physiotherapy (62.0%)** referrals, although these are smaller volume departments.
8. **Admission rate is flat across age, gender and department** (about 48–53%), so no single group is driving admissions.

## 💡 Recommendations

- **Reduce wait times:** set a target (for example, 75% of patients seen within 30 minutes) and monitor it monthly on the dashboard.
- **Plan staffing around peaks** such as the high-volume months, and review the winter period (Jan–Feb 2024) when delays were highest.
- **Improve survey capture** with a short end-of-visit survey (QR code / SMS) to lift the response rate above 27%.
- **Capture the reason for visit and referral reason** to understand why most patients have no referral.
- **Prioritise Neurology, Gastroenterology and Physiotherapy** pathways for a wait-time review.

## ⚠️ Limitations & Future Scope

- The period covered is **Apr 2023 – Oct 2024**; January–March exist only for 2024 and November–December only for 2023. When both years are selected, month totals are **not like-for-like** (for example, August shows 1,024 patients because it combines 2023 and 2024).
- The `Delay` rule (> 30 minutes) is a business assumption and can be adjusted.
- The data has no triage level, diagnosis or time-of-day in the cleaned file, which limits root-cause analysis.
- **Future scope:** add visit **hour/shift** analysis (the raw file contains the timestamp), a wait-time target KPI, year-over-year comparison measures, and a Power BI version.

## ▶️ How to Use

1. Clone or download this repository.
2. (Optional) Open `data_cleaning.ipynb` and run all cells to regenerate `Cleaned_Hospital_Data.csv` from the raw file.
3. Open `hospital_Patient_Analysis.xlsx` in **Microsoft Excel (2016 or later / Microsoft 365 with Power Pivot enabled)**.
4. Go to the **Dashbord** sheet and use the **Year** and **Month** slicers to explore the data.

## 👤 Author

**Prem Kumar**
BCA Student | Aspiring Data Analyst
📧 prem.learnandshare@gmail.com
🔗 GitHub: https://share.google/dMsGIdk1IQpR5bgNE

---
⭐ If you found this project useful, please consider giving it a star!
