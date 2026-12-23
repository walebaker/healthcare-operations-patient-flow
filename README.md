# Healthcare Operations & Patient Flow Analytics (SQL, Python & Power BI)

## Executive Summary
Hospital outpatient clinics and emergency departments face persistent tension between clinical Service Level Agreement (SLA) wait-time targets, uneven weekday demand surges, and missed appointment (Did-Not-Attend / No-Show) leakage. Using a structured **12,000-encounter hospital service dataset** modeled across five clinical departments, this project combines **Python**, **SQL**, and an interactive **Power BI Star Schema dashboard** to diagnose flow bottlenecks and formulate actionable operational recommendations.

![Power BI Interactive Executive Dashboard](powerbi_dashboard_preview.png)

---

## Key Operational & Service Utilization Findings
1. **Cardiology & Orthopaedics Drive the Highest SLA Breach Rates:**
   * **Cardiology Clinic** exceeded its 30-minute clinical SLA target on **60.7%** of completed encounters (mean wait **41.84 mins** across **2,402** scheduled visits), followed by **Orthopaedics (50.6%** breaching its 45-minute SLA) and **Emergency Medicine (49.9%** breaching its 60-minute SLA).
   * **Diagnostic Imaging** maintained the strongest flow compliance (**31.8%** breach rate; mean wait ~26 mins vs. 30-minute target).
2. **Predictable Monday–Tuesday Congestion Surge:**
   * System-wide mean waiting times peaked on **Mondays (~59.2 mins)** and **Tuesdays (~58.4 mins)**—nearly **23% higher** than Wednesday–Friday averages (~47.5 mins)—reflecting weekend referral backlog accumulation against static clinic staffing schedules.
3. **Outpatient No-Show (DNA) Leakage:**
   * **Orthopaedics (12.3%)** and **Cardiology Clinic (10.0%)** recorded the highest Did-Not-Attend rates, representing substantial unutilized specialist consultation capacity.

![Healthcare Operations Python and SQL KPIs](healthcare_operations_kpis.png)
![Power BI Interactive Executive Dashboard](powerbi_dashboard_preview.png)

---

## Power BI Business Intelligence Architecture & Tooling
* **Automated Cloud Ingestion (`Power Query` / Web Connector):** Connected **Power BI Service** directly to the version-controlled GitHub raw CSV endpoints (`fact_patient_visits.csv` and `dim_departments.csv`) using anonymous web authentication, ensuring reproducible data refreshes without local file dependencies.
* **Relational Star-Schema Modeling (`1:*` Cardinality):** Engineered a clean Star Schema linking the dimension table (`dim_departments[department]`, 1-side) to the encounter fact table (`fact_patient_visits[department]`, many-side) to prevent redundant SLA and capacity attribute storage across 12,000 encounter rows.
* **Executive KPI Cards & Interactive Cross-Filtering:**
  * Built top-level KPI cards tracking **Scheduled Visits (`Count of visit_id`)**, **Mean Waiting Time (`Average of wait_time_mins`)**, and **No-Show / DNA Rate (`Average of no_show_flag`)**.
  * Paired a **Clustered Column Chart** (Actual Mean Wait vs. Clinical SLA Target by Department) with a **Clustered Bar Chart** (No-Show Rate by Department), enabling single-click departmental cross-filtering (e.g., isolating **Cardiology Clinic** to dynamically update KPI cards to `2.402K` visits, `41.84` mins mean wait, and `0.10` no-show rate).
* **Core DAX Measures:**
  ```dax
  Completed Visits = CALCULATE(COUNT(fact_patient_visits[visit_id]), fact_patient_visits[no_show_flag] = 0)
  SLA Breach % = DIVIDE(CALCULATE([Completed Visits], fact_patient_visits[wait_time_mins] > dim_departments[sla_target_mins]), [Completed Visits], 0)
  No-Show Rate % = DIVIDE(CALCULATE(COUNT(fact_patient_visits[visit_id]), fact_patient_visits[no_show_flag] = 1), COUNT(fact_patient_visits[visit_id]), 0)
  ```

---

## Actionable MBA Healthcare Operations Recommendations
* **1. Dynamic Early-Week Flex Staffing (Monday–Tuesday):** Reallocate 15–20% of routine follow-up clinic slots in **Cardiology** and **Orthopaedics** from Mondays/Tuesdays to Wednesday–Thursday mornings, dedicating early-week capacity to urgent triage and post-weekend backlog clearance.
* **2. Automated SMS/Portal Reminders & Risk-Stratified Overbooking:** Deploy automated 72-hour and 24-hour digital appointment reminders alongside a controlled **8–10% dynamic overbooking buffer** in **Orthopaedics** and **Cardiology** to offset predictable 10–12% DNA leakage without increasing overtime.
* **3. Fast-Track Triage Pathways:** Establish nurse-led diagnostic pre-workup protocols (ECG/echocardiogram prior to consultant review) in **Cardiology Clinic** to cut door-to-clinician waiting times below the 30-minute SLA threshold.

---

## Repository Structure
* `01_hospital_waiting_time_operations.ipynb` — End-to-end Jupyter Notebook containing encounter data simulation, SQLite relational KPI queries, and multi-panel operational visualizations.
* `fact_patient_visits.csv` & `dim_departments.csv` — Star-schema fact and dimension tables powering the Power BI semantic model.
* `powerbi_dashboard_preview.png` — Exported interactive Power BI executive report featuring departmental cross-filtering.
* `healthcare_operations_kpis.png` — Exported 4-panel Python/SQL operational bottleneck analysis.

---

### Author
**Adewale David Taiwo** — MBA Health Business Management | MSc Protein Science & Biotechnology | Data Scientist & Healthcare Operations Analyst  
[Connect on LinkedIn](https://linkedin.com)
