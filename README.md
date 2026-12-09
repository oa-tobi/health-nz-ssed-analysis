# Health New Zealand (Te Whatu Ora): An Analysis of the 6-Hour Shorter Stays in Emergency Departments (SSED) Target
Analysis of the Health New Zealand (Te Whatu Ora) 6-hour Shorter Stays in Emergency Departments (SSED) target, patient flow, and bottlenecks.

<img width="1742" height="980" alt="Power BI Dashboard Screenshot" src="https://github.com/user-attachments/assets/6a1099fe-fd45-4ec4-b61d-8984508682c3" />


## Project Background
Emergency Departments (EDs) serve as the key entry point into the acute care system for Health New Zealand (Te Whatu Ora). Yet, it routinely experiences constant overcrowding and prolonged wait times for patients.
The purpose of this analysis is to uncover the root-cause of prolonged wait times across Te Whatu
Ora Emergency Departments, against the 95% benchmark of the national 6-hour Shorter Stays in Emergency Departments (SSED) target.
A dataset from Kaggle was selected—_Emergency Department Patient Flow Dataset_ as an operational proxy for this project.

**Insights and recommendations are provided on the following key areas:**
1. SSED Target Compliance Rate: An evaluation of Health NZ’s baseline performance
against the 95% national benchmark
2. Shift Patterns: Pinpoints peak congestion periods that require roster adjustments or resource allocation.
3. Patient Disposition: Evaluates whether inpatient admission delays (e.g. ward bed availability) drive extended ED stays

**Project Resources & Original Works**
1. [ Full Analytical Report (PDF)](https://github.com/user-attachments/files/36120033/Te.Whatu.Ora.pdf)
2. [Download Power BI Dashboard (Te Whatu Ora.pbix)](./Te%20Whatu%20Ora.pbix)
3. [Download Cleaned Dataset (Health NZ Cleaned.csv)](./Health%20NZ%20Cleaned.csv)
## Data Structure & Cleaning
This dataset comprised of 10,000 patient visits across 21 raw variables. Through data manipulation and cleaning in Excel Power Query, it was streamlined to 13 core analytical columns, covering: 
1. **Flow Metrics:** Arrival Date (2023), Length of Stay (rounded to 30-minute intervals), Triage
Wait Time(minutes), Doctor Wait Time(minutes)
2. **Clinical Attributes:** Triage Level, Department, Chief Complaint, Doctors on Duty, Disposition
3. **Patient Demographics & Experience:** Age Group, Gender, Ethnicity (Engineered to reflect
New Zealand demographic distributions), Satisfaction Score

## Executive Summary 
Four main points were derived from the findings:
1. Across 10,000 visits, the 6-hour SSED target was met **8,817 times**, producing an **88.17% compliance rate.** leading to a **6.83** percentage-point shortfall from the 95% national benchmark.

2. Doctor staffing shortage in **January-February** led to a rise in the average length of stay for patients from **January to a peak in April** before declining.
<img width="1348" height="768" alt="Screenshot 2026-12-09 212054" src="https://github.com/user-attachments/assets/2a768349-5e51-4a4e-992d-b8c49b30db92" />


3. Roughly **69.82%** of patient visits result in a discharge with a shorter
average length of stay **(2.82hours)**. Whereas **21.17%** result in admission with a longer average
length of stay **(4.48 hours)**.

4. Triage wait times scale appropriately with triage acuity, confirming urgent cases are prioritized. High severity cases experience shorter average wait times **(9.20mins)** for triage and clinician review, Low severity cases wait longer **(25.23mins)**, while Medium severity sit in between at **(20.80mins)**

## Recommendations 
1. To address the lengthy wait times for admitted patients, hospitals should establish a “Discharge Transit Lounge” (a dedicated “waiting-to-go-home” space) designed for medically cleared inpatient departures.
2. To gain control of the January-February staffing dip that triggers a multi-month patient backlog, Te Whatu Ora should develop a seasonal staffing roster. 
