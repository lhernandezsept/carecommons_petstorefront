# Case Study 1: Preventing Statutory Audit Fines & Overtime Burn via Real-Time Biosecurity Gates

**Module:** `1. Storefront Logistics` (`Float Board` & `Live Operational Roster`)  
**Core Artifacts:** `sql/08_staff_shift_regimens.sql` • `prototype/staff-operations_prototype.html` • `floor_shift_roster_2026_12_13.csv`  
**Governance Baseline:** `PRJ-104` • **8 Ill. Adm. Code § 25.120** (`n = 190` active profiles • `n = 282` stays • `0` referential integrity errors)

---

## 1. Risk & Cost Exposure
In a regulated animal care facility, static paper shift checklists create three high-cost exposures:
* **Statutory Inspection Citations:** Missed quaternary disinfectant dwell logs or expired vaccination intake violate **8 Ill. Adm. Code § 25.120** sanitary and animal health mandates.
* **Clinical Medication Errors:** High-acuity senior and medical cohorts require time-locked dosing windows that get buried in routine daycare checklists.
* **Reactive Overtime Burn:** Uneven workload spikes across play yards force managers to call in unplanned overtime when floor leads become overloaded.

---

## 2. Governance Control & Architecture
* **Hard Check-In Compliance Gates (`vw_vaccine_compliance_audit`):** Blocks floor release if mandatory immunization records (`Rabies`, `DHPP`, `Bordetella`) are expired or missing.
* **Risk-Tiered Float Board:** Separates staff into **High Workload** zone leads (`Devon T.`, `Maya R.`) vs. **Steady Level** active floaters (`Carlos M.`, `Elena S.`) with live **Support Pressure** scoring (`0–100`).
* **One-Click Float Relief Dispatch:** Reassigns urgent `🚨 Float Risk`, `💊 Care / Med`, or `🧼 IL § 25.120` tasks to available floaters in real time without adding headcount.

---

## 3. Quantified ROI (Sanitized Dataset)
* **0 Audit & Integrity Breaches:** Enforced 100% check-in compliance across **282 active stays**, intercepting **8 vaccine holds** and **250 medication/handling alerts** with **0 referential integrity errors**.
* **Dynamic Workload Rebalancing:** Eliminated mid-shift bottlenecks by routing micro-burst tasks from overloaded zones to active floaters.
