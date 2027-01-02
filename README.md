# Storefront Navigator (PRJ-104)
# Storefront Navigator (PRJ-104)
### Relational Data Governance & Operations Suite for Regulated Animal Care

An end-to-end data governance and operations platform built with **PostgreSQL**, **Python**, and **role-based web consoles** for a 3,500 sq. ft. boarding, daycare, and grooming facility governed by **8 Ill. Adm. Code § 25.120**.

* **Compliance & Security:** Enforces 4-layer Row-Level Security, automated vaccine check-in gates, and enclosure weight caps (`≤ 25.0 lbs`) across **190 active profiles** and **282 stays** (**0 integrity errors**).
* **Data-Backed Capacity:** Aggregates operational records into a Zero-PII cohort snapshot (`vw_partner_population_insights`), using statistical testing (`r = -0.236, p < 0.0001`) to set senior/medication staffing ratios and a **50-unit holiday boarding layout**.
* **Live Interactive Hub:** [Open Storefront Navigator →](https://github.io)

---

### Core Governance & Analytics Pipelines

| Domain | Data Source | SQL / Python Pipeline |
| :--- | :--- | :--- |
| **First-Pass Yield & Bottlenecks** | `data/ops_fpy_bottlenecks.csv` | `sql/10_fpy_bottleneck_analytics.sql` |
| **Route Sequence Validation** | `data/transport_samples/transport_route_performance_eval.csv` | `scripts/analyze_transport_sequence.py` |
| **Zero-Slack Capacity & Float Relief** | `data/ops_zero_slack_capacity.csv` | `sql/11_zero_slack_capacity_view.sql` |
| **COPQ & Margin Governance** | `data/daily_ops_log.csv` | `sql/daily_ops_governance.sql` |

---

### 📑 Repository Navigation Index
* [**00. Interactive Operational Prototypes (Quick-Jump Hub)**](#00--interactive-operational-prototypes-quick-jump-hub) *(Always Open)*
* [**01. End-to-End Database Pipeline Architecture**](#01-end-to-end-database-pipeline-architecture)
* [**02. Operational Modules & Live Web Consoles (2.1 – 2.4)**](#02-operational-modules--live-web-consoles)
* [**03. 4-Layer Data Governance & Illinois Regulatory QA**](#03-4-layer-data-governance--illinois-regulatory-qa)
* [**04. Repository Index & Data Dictionary**](#04-repository-index--data-dictionary)
* [**05. Pipeline Validation & Database Architecture Proof**](#05-pipeline-validation--database-architecture-proof)
* [**06. Statistical Operating Markers, Floor Plan & 2027 Revenue Forecast**](#06-statistical-operating-markers-floor-plan--2027-revenue-forecast)

---

## 00. 🚀 Interactive Operational Prototypes (Quick-Jump Hub)
Explore all live, browser-based operational workflows hosted on GitHub Pages:

| Prototype Hub: Operational Module | Live Web App | Relational Schema & Audit SQL | Sample Dataset |
| :--- | :--- | :--- | :--- |
| **0. Project Charter (PRJ-104)** | [Launch Project Charter](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/project_charter_overview.html) | `projects` • `objectives` • `milestones` • `stakeholders` | PRJ-104 Governance Baseline |
| **1. Storefront Logistics** *(Float Board & Floor Compliance)* | [Launch Storefront Console](https://github.io) | `sql/08_staff_shift_regimens.sql` | `floor_shift_roster_2026_12_13.csv` |
| **2. Pet Services** *(Milestone Traceability & Stage Cutoffs)* | [Launch Service Progress](https://github.io) | `sql/service_progress_schema.sql` | `data/progress_samples/` |
| **3. Van Route** *(Driver Dispatch & Route Compliance)* | [Launch Transport Console](https://github.io) | `sql/07_transport_routing.sql` • `scripts/analyze_transport_sequence.py` | `data/transport_samples/transport_route_performance_eval.csv` |
| **4. Manager Console** *(1. Manager: Checkout & 2. Manager: Rubric)* | [Launch Escalation Hub](https://github.io) | `sql/daily_ops_governance.sql` | `data/daily_ops_log.csv` |

> **Storefront Navigator — Executive Portfolio & Governance Hub:** [Launch Live Storefront Navigator →](https://github.io)  
> *Interactive executive hub showcasing real-time compliance KPIs (`0 Audit Breaches`, `$0 Revenue Leak`, `15-Min Route SLA`, `100% COPQ Tracked`) and role-scoped operational prototypes.*

---

<a id="01-end-to-end-database-pipeline-architecture"></a>
<details>
<summary><strong>01. End-to-End Database Pipeline Architecture</strong> <em>(Click to expand)</em></summary>

<br>

| Operational Module | Upstream Source Tables | Module Schema / SQL View | Downstream Governance Output |
| :--- | :--- | :--- | :--- |
| **1. Storefront Logistics** | `portfolio_pets`, `portfolio_service_bookings` | `sql/08_staff_shift_regimens.sql` (`vw_vaccine_compliance_audit`) | Enforces check-in vaccine holds, `≤ 25.0 lbs` enclosure caps & Float Board relief |
| **2. Pet Services** | `portfolio_service_bookings`, `portfolio_service_billings` | `sql/service_progress_schema.sql` (`vw_pet_active_progress`) | Locks stage history (`ON DELETE RESTRICT`), enforces 60% cutoffs & syncs add-on billing |
| **3. Van Route** | `portfolio_pets`, `portfolio_service_bookings` | `sql/07_transport_routing.sql` + `analyze_transport_sequence.py` | Enforces 4/6 vehicle crate locks & validates 15-min curbside SLA variance |
| **4. Manager Console** | All 3 Modules + `portfolio_service_billings` | `sql/daily_ops_governance.sql` (`vw_daily_ops_financial_impact`) | Consolidates GREEN/YELLOW/RED triage into First-Pass Yield (FPY) & COPQ |

</details>

---

<a id="02-operational-modules--live-web-consoles"></a>
<details>
<summary><strong>02. Operational Modules & Live Web Consoles (Modules 2.1 – 2.4)</strong> <em>(Click to expand)</em></summary>

<br>

<details>
<summary><strong>2.1 Storefront Logistics — Float Board & Floor Compliance Module (2026)</strong></summary>

<br>

* **Live App:** [Launch Live Storefront Console (Float Board) →](https://github.io)
* **Highlights:** Real-time Support Pressure scoring, High Workload vs. Steady Level floater dispatch, and **8 Ill. Adm. Code § 25.120** sanitation & medication sign-offs.

Role-based operational execution and biosecurity compliance tracker built for our 3,500 Sq. Ft. Portage Park facility under 8 Ill. Adm. Code § 25.120. Tracks floor staff shift completion progress bars alongside a manager oversight console for assigning sanitation regimens, broadcasting urgent care alerts, and auditing shift sign-offs.

**Key Deliverables**
* **Relational Schema & Compliance View:** `sql/08_staff_shift_regimens.sql` — PostgreSQL DDL enforcing sanitation/alert status constraints and `vw_manager_shift_compliance` progress rollups.
* **Interactive Staff & Manager Console:** `prototype/staff-operations_prototype.html` — Standalone web app with Storefront View operational controls, live completion progress bars, Live Operational Roster (Saturday, Dec 13, 2026), Next-Day Published Logistics (Sunday, Dec 14, 2026), and SQL audit logging.

</details>

<details>
<summary><strong>2.2 Pet Services — Live Milestone Traceability & Cutoff Module (2026)</strong></summary>

<br>

* **Live App:** [Launch Live Service Progress →](https://github.io) | [View HTML Source](prototype/pet_progress_prototype.html)
* **Highlights:** Synchronized Client View / Staff View milestone tracking (`20% → 100%`), automated `DECLINED_CUTOFF` enforcement past 60%, and real-time invoice reconciliation.

Upgrades static end-of-day pet care reports into an interactive, milestone-driven progress bar embedded in client pet profiles. Staff log standard care tasks once, automatically advancing client visibility while enabling structured mid-service check-ins (photo requests, eligible add-on services, and care notes) governed by stage-based cutoff rules.

**Key Deliverables**
* **Relational Schema & Audit View:** `sql/service_progress_schema.sql` — PostgreSQL DDL tables (`ON DELETE RESTRICT` auditability) and `vw_pet_active_progress` view.
* **2026 Synthetic Sample Datasets:** `data/progress_samples/` — 5 relational CSVs covering Daycare, Grooming, Boarding, and Transport workflows.
* **Interactive UX Prototype:** `prototype/pet_progress_prototype.html` — Standalone browser prototype with a Client View / Staff View toggle, stage cutoff enforcement, and real-time billing updates.
* **Full Data Dictionary:** `PROGRESS_TRACKER_README.md` — Detailed table specifications and cutoff rules.

**How to Test:** Switch between **Client View** and **Staff View**, advance live milestone stages (`20% → 100%`), submit mid-service photo/add-on requests, and test stage-based cutoff rules across 4 active 2026 bookings:

| Pet & Booking ID | Service | Active Stage | Interactive Test Scenario | 2026 Billing Impact |
| :--- | :--- | :--- | :--- | :--- |
| **Barnaby (`BKG-2026-101`)** | Daycare | Stage 3 (60%) | Fulfilled Dremel Nail Grind add-on (`+$22.00`) | `$52.00 → $74.00` |
| **Luna (`BKG-2026-102`)** | Grooming | Stage 2 (40%) | Fulfilled mid-bath `PHOTO_UPDATE` check-in | `$95.00` |
| **Mateo (`BKG-2026-103`)** | Boarding | Stage 4 (80%) | Senior mobility ramp log + `CARE_NOTE_UPDATE` | `$78.00` |
| **Cleo (`BKG-2026-104`)** | Transport | Stage 3 (60%) | Enforces `DECLINED_CUTOFF` on ineligible add-ons | `$40.00` |

</details>

<details>
<summary><strong>2.3 Van Route — Daily Transport & Route Compliance Module (2026)</strong></summary>

<br>

* **Live App:** [Launch Live Transport Console →](https://github.io) | [View HTML Source](prototype/driver_route_prototype.html)

