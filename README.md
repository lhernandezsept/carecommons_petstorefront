# Storefront Navigator (`PRJ-104`)
**Relational Data Governance & Operations Suite for Regulated Animal Care**

An end-to-end data governance and operations platform built with **PostgreSQL, Python, and role-based web consoles** for a 3,500 sq. ft. boarding, daycare, and grooming facility governed by **8 Ill. Adm. Code § 25.120**.

* **Compliance & Security:** Enforces 4-layer Row-Level Security, automated vaccine check-in gates, and enclosure weight caps (`≤ 25.0 lbs`) across `190` active profiles and `282` stays (`0` integrity errors).
* **Data-Backed Capacity:** Aggregates operational records into a Zero-PII cohort snapshot (`vw_partner_population_insights`), using statistical testing (`r = -0.236, p < 0.0001`) to set senior/medication staffing ratios and a 50-unit holiday boarding layout.
* **Live Interactive Hub:** **[Open Storefront Navigator →](https://lhernandezsept.github.io/carecommons_petstorefront/)**

### Core Governance & Analytics Pipelines

| Domain | Data Source | SQL / Python Pipeline |
| :--- | :--- | :--- |
| **First-Pass Yield & Bottlenecks** | `data/ops_fpy_bottlenecks.csv` | `sql/10_fpy_bottleneck_analytics.sql` |
| **Route Sequence Validation** | `data/transport_samples/transport_route_performance_eval.csv` | `scripts/analyze_transport_sequence.py` |
| **Zero-Slack Capacity & Float Relief** | `data/ops_zero_slack_capacity.csv` | `sql/11_zero_slack_capacity_view.sql` |
| **COPQ & Margin Governance** | `data/daily_ops_log.csv` | `sql/daily_ops_governance.sql` |

<details>
<summary><strong>⚖️ Regulatory Scope & Core Relational Schema Details</strong></summary>

* **Regulatory Scope:** Illinois Animal Welfare Act (`225 ILCS 605` / `8 Ill. Adm. Code § 25.120`), Illinois Animal Control Act, Illinois Veterinary Confidentiality Principles (`225 ILCS 115/25.17(e)`), and `CAN-SPAM Act`.
* **Core Relational Tables:** `portfolio_clients.csv` (`1:N`) → `portfolio_pets.csv` (`1:N`) → `portfolio_service_bookings.csv` & `portfolio_service_billings.csv`.
</details>

### 📑 Repository Navigation Index
* [**00. Interactive Operational Prototypes (Quick-Jump Hub)**](#00-quick-jump-hub) *(Always Open)*
* [**01. End-to-End Database Pipeline Architecture**](#01-pipeline-architecture)
* [**02. Operational Modules & Live Web Consoles (2.1 – 2.4)**](#02-operational-modules)
* [**03. 4-Layer Data Governance & Illinois Regulatory QA**](#03-data-governance-qa)
* [**04. Repository Index & Data Dictionary**](#04-repository-index)
* [**05. Pipeline Validation & Database Architecture Proof**](#05-pipeline-validation)
* [**06. Statistical Operating Markers, Floor Plan & 2027 Revenue Forecast**](#06-statistical-analytics)

---

<a id="00-quick-jump-hub"></a>
## 00. 🚀 Interactive Operational Prototypes (Quick-Jump Hub)

Explore all four live, browser-based operational workflows hosted on **[GitHub Pages Prototype Hub](https://lhernandezsept.github.io/carecommons_petstorefront/)**:

| Operational Module | Live Web App | Relational Schema & Audit SQL | Sample Dataset |
| :--- | :--- | :--- | :--- |
| **0. Project Charter (`PRJ-104`)** | **[Launch Project Charter](https://lhernandezsept.github.io/carecommons_petstorefront/)** | `projects` • `objectives` • `milestones` • `stakeholders` | `PRJ-104` Governance Baseline |
| **1. Storefront Logistics** *(Float Board & Floor Compliance)* | **[Launch Storefront Console](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/staff-operations_prototype.html)** | `sql/08_staff_shift_regimens.sql` | `floor_shift_roster_2026_12_13.csv` |
| **2. Pet Services** *(Milestone Traceability & Stage Cutoffs)* | **[Launch Service Progress](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html)** | `sql/service_progress_schema.sql` | `data/progress_samples/` |
| **3. Van Route** *(Driver Dispatch & Route Compliance)* | **[Launch Transport Console](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/driver_route_prototype.html)** • **[View Statistical Chart](https://github.com/lhernandezsept/carecommons_petstorefront/blob/main/diagrams/19_transport_sequence_validation.png)** | `sql/07_transport_routing.sql` • `scripts/analyze_transport_sequence.py` | `data/transport_samples/transport_route_performance_eval.csv` |
| **4. Manager Console** *(1. Manager: Checkout & 2. Manager: Rubric)* | **[Launch Escalation Hub](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/manager-queue_ops_escalation_hub.html)** | `sql/daily_ops_governance.sql` | `data/daily_ops_log.csv` || **2. Pet Services** *(Milestone Traceability & Stage Cutoffs)* | **[Launch Service Progress](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html)** | `sql/service_progress_schema.sql` | `data/progress_samples/` |

---

### Storefront Navigator Preview

[![Storefront Navigator — Executive Portfolio & Governance Hub](diagrams/storefront_navigator_live.png)](https://lhernandezsept.github.io/carecommons_petstorefront/)

> **[Launch Live Storefront Navigator →](https://lhernandezsept.github.io/carecommons_petstorefront/)** • Interactive executive hub showcasing real-time compliance KPIs (`0 Audit Breaches`, `$0 Revenue Leak`, `15-Min Route SLA`, `100% COPQ Tracked`) and role-scoped operational prototypes.

---

---

---

<a id="01-pipeline-architecture"></a>
<details>
<summary><strong>01. End-to-End Database Pipeline Architecture</strong> <em>(Click to expand)</em></summary>

```mermaid
flowchart TD
    DB[("<b>PostgreSQL Core</b><br/>Clients • Pets • Bookings • Invoices")]

    DB --> M1["<b>1. Storefront Logistics</b><br/>Shift Roster &amp; Health Gates"]
    DB --> M2["<b>2. Pet Services</b><br/>Milestones &amp; Stage Cutoffs"]
    DB --> M3["<b>3. Van Route</b><br/>Crate Locks &amp; Route QA"]

    M1 & M2 & M3 --> HUB["<b>4. Manager Console</b><br/>Checkout Triage • Quality Rubric • COPQ"]

    style DB fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style M1 fill:#1e293b,stroke:#475569,color:#f8fafc
    style M2 fill:#1e293b,stroke:#475569,color:#f8fafc
    style M3 fill:#1e293b,stroke:#475569,color:#f8fafc
    style HUB fill:#0f172a,stroke:#fbbf24,stroke-width:2px,color:#f8fafc
```

| Operational Module | Upstream Source Tables | Module Schema / SQL View | Downstream Governance Output |
| :--- | :--- | :--- | :--- |
| **1. Storefront Logistics** | `portfolio_pets`, `portfolio_service_bookings` | `sql/08_staff_shift_regimens.sql` (`vw_vaccine_compliance_audit`) | Enforces check-in vaccine holds, `≤ 25.0 lbs` enclosure caps & Float Board relief |
| **2. Pet Services** | `portfolio_service_bookings`, `portfolio_service_billings` | `sql/service_progress_schema.sql` (`vw_pet_active_progress`) | Locks stage history (`ON DELETE RESTRICT`), enforces `60%` cutoffs & syncs add-on billing |
| **3. Van Route** | `portfolio_pets`, `portfolio_service_bookings` | `sql/07_transport_routing.sql` + `analyze_transport_sequence.py` | Enforces `4/6` vehicle crate locks & validates 15-min curbside SLA variance |
| **4. Manager Console** | All 3 Modules + `portfolio_service_billings` | `sql/daily_ops_governance.sql` (`vw_daily_ops_financial_impact`) | Consolidates `GREEN/YELLOW/RED` triage into **First-Pass Yield (FPY)** & **COPQ** |

---

</details>
<a id="02-operational-modules"></a>
<details>
<summary><strong>02. Operational Modules & Live Web Consoles (Modules 2.1 – 2.4)</strong> <em>(Click to expand)</em></summary>

<details>
<summary><strong>2.1 Storefront Logistics — Float Board & Floor Compliance Module (2026)</strong></summary>

#### Storefront Logistics & Float Board Preview

[![1. Storefront Logistics — Float Board & Floor Compliance Console](diagrams/20_staff_manager_ui.png)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/staff-operations_prototype.html)

> **[Launch Live Storefront Console (`Float Board`) →](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/staff-operations_prototype.html)** • Real-time Support Pressure scoring, **High Workload vs. Steady Level** floater dispatch, and **8 Ill. Adm. Code § 25.120** sanitation & medication sign-offs.

Role-based operational execution and biosecurity compliance tracker built for our **3,500 Sq. Ft. Portage Park facility** under **8 Ill. Adm. Code § 25.120**. Tracks floor staff shift completion progress bars alongside a manager oversight console for assigning sanitation regimens, broadcasting urgent care alerts, and auditing shift sign-offs.

### Key Deliverables

- **Relational Schema & Compliance View:** [`sql/08_staff_shift_regimens.sql`](sql/08_staff_shift_regimens.sql) — PostgreSQL DDL enforcing sanitation/alert status constraints and `vw_manager_shift_compliance` progress rollups.
- **Interactive Staff & Manager Console:** [`prototype/staff-operations_prototype.html`](prototype/staff-operations_prototype.html) — Standalone web app with **Storefront View** operational controls, live completion progress bars, **Live Operational Roster (Saturday, Dec 13, 2026)**, **Next-Day Published Logistics (Sunday, Dec 14, 2026)**, and SQL audit logging.

---

</details>

<details>
<summary><strong>2.2 Pet Services — Live Milestone Traceability & Cutoff Module (2026)</strong></summary>

#### Pet Services & Stage Cutoff Preview

[![2. Pet Services — Live Milestone Traceability & Stage Cutoff Console](diagrams/17_interactive_progress_ui.png)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html)

> **[Launch Live Service Progress →](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html)** • Synchronized **Client View / Staff View** milestone tracking (`20% → 100%`), automated `DECLINED_CUTOFF` enforcement past 60%, and real-time invoice reconciliation.

Upgrades static end-of-day pet care reports into an **interactive, milestone-driven progress bar** embedded in client pet profiles. Staff log standard care tasks once, automatically advancing client visibility while enabling structured mid-service check-ins (photo requests, eligible add-on services, and care notes) governed by stage-based cutoff rules.

### Key Deliverables
- **Relational Schema & Audit View:** [`sql/service_progress_schema.sql`](sql/service_progress_schema.sql) — PostgreSQL DDL tables (`ON DELETE RESTRICT` auditability) and `vw_pet_active_progress` view.
- **2026 Synthetic Sample Datasets:** [`data/progress_samples/`](data/progress_samples/) — 5 relational CSVs covering Daycare, Grooming, Boarding, and Transport workflows.
- **Interactive UX Prototype:** [`prototype/pet_progress_prototype.html`](prototype/pet_progress_prototype.html) — Standalone browser prototype with a **Client View / Staff View** toggle, stage cutoff enforcement, and real-time billing updates.
- **Full Data Dictionary:** [`PROGRESS_TRACKER_README.md`](PROGRESS_TRACKER_README.md) — Detailed table specifications and cutoff rules.

### Interactive Client & Staff Prototype (Live Web App)

[![Launch Live Interactive Prototype](https://img.shields.io/badge/Launch_Live_Interactive_Prototype-1f883d?style=for-the-badge)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html) [![View HTML Source](https://img.shields.io/badge/View_HTML_Source-0969da?style=for-the-badge)](prototype/pet_progress_prototype.html)

[![Interactive Pet Service Progress Prototype Preview](diagrams/17_interactive_progress_ui.png)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/pet_progress_prototype.html)

*Click the badge or preview image above to launch the live interactive **Client View / Staff View** prototype.*

> **How to Test:** Switch between **Client View** and **Staff View**, advance live milestone stages (`20%` → `100%`), submit mid-service photo/add-on requests, and test stage-based cutoff rules across 4 active 2026 bookings:

| Pet & Booking ID | Service | Active Stage | Interactive Test Scenario | 2026 Billing Impact |
|---|---|---|---|---|
| **Barnaby** (`BKG-2026-101`) | Daycare | Stage 3 (`60%`) | Fulfilled `Dremel Nail Grind` add-on (`+$22.00`) | `$52.00` → **`$74.00`** |
| **Luna** (`BKG-2026-102`) | Grooming | Stage 2 (`40%`) | Fulfilled mid-bath `PHOTO_UPDATE` check-in | **`$95.00`** |
| **Mateo** (`BKG-2026-103`) | Boarding | Stage 4 (`80%`) | Senior mobility ramp log + `CARE_NOTE_UPDATE` | **`$78.00`** |
| **Cleo** (`BKG-2026-104`) | Transport | Stage 3 (`60%`) | Enforces `DECLINED_CUTOFF` on ineligible add-ons | **`$40.00`** |

</details>

<details>
<summary><strong>2.3 Van Route — Daily Transport & Route Compliance Module (2026)</strong></summary>

#### Van Route Dispatch & Statistical Validation Preview

[![3. Van Route — Transport Sequence & Cohort Care-Density Validation](diagrams/19_transport_sequence_validation.png)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/driver_route_prototype.html)

> **[Launch Live Transport Console →](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/driver_route_prototype.html)** • Pre-departure vehicle crate locks (`4/6 crates`), 15-minute curbside SLA tracking, and statistical cohort capacity validation (`r = -0.236, p < 0.0001`).

End-to-end route optimization and driver dispatch workflow anchored at our **Portage Park, Chicago (`60641`)** hub. Calculates capacity-constrained pickup/dropoff manifests, locks dispatch schedules prior to departure, and equips drivers with a mobile-ready sequential stop tracker that triggers real-time owner status alerts.

### Key Deliverables

- **Relational Schema & Audit View:** [`sql/07_transport_routing.sql`](sql/07_transport_routing.sql) — PostgreSQL DDL enforcing crate capacity caps, manifest lock states, and immutable stop check-in timestamps.
- **Route Optimization Engine:** [`scripts/optimize_daily_routes.py`](scripts/optimize_daily_routes.py) — Python solver grouping Chicago neighborhood pickups and drop-offs within 15-minute SLA windows.
- **2026 Synthetic Dispatch Datasets:** [`data/transport_samples/`](data/transport_samples/) — Sample route manifests, vehicle crate assignments, and sequential stop logs.
- **Interactive Driver Console:** [`prototype/driver_route_prototype.html`](prototype/driver_route_prototype.html) — Mobile-ready driver dispatch prototype with pre-departure manifest locks and one-tap stop execution (`ARRIVED`, `PET_BOARDED`, `COMPLETED`).

### Interactive Driver Route & Dispatch Console (Live Web App)

[![Launch Live Transport Prototype](https://img.shields.io/badge/Launch_Live_Transport_Prototype-1f883d?style=for-the-badge)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/driver_route_prototype.html) [![View HTML Source](https://img.shields.io/badge/View_HTML_Source-0969da?style=for-the-badge)](prototype/driver_route_prototype.html)

---

</details>

<details>
<summary><strong>2.4 Manager Console — Deviation Triage, Checkout & Quality Rubric (2026)</strong></summary>

[![Launch Live manager-queue_ops_escalation_hub](https://img.shields.io/badge/Launch_Live_Ops_%26_Escalation_Hub-1f883d?style=for-the-badge)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/manager-queue_ops_escalation_hub.html) [![View HTML Source](https://img.shields.io/badge/View_HTML_Source-0969da?style=for-the-badge)](prototype/manager-queue_ops_escalation_hub.html)

![Hub-and-Spoke Operational Visibility Architecture](diagrams/21_hub_and_spoke_ops_governance.png)

### Interactive manager-queue_ops_escalation_hub (Live Web App)

![Interactive manager-queue_ops_escalation_hub UI Preview](diagrams/22_ops_escalation_hub_ui.png)

**Daily Operations Pulse — Siloed Department Visibility & Executive Escalation:**

To eliminate handoff blind spots across noisy floor environments, support teams, storefront staff, and senior leadership, this repository includes a **Hub-and-Spoke Operational Governance System** anchored to a single source of truth.

### Key Deliverables & Architecture
* **Single Source of Truth ([`data/daily_ops_log.csv`](data/daily_ops_log.csv)):** Tracks shift-level status (`GREEN` / `YELLOW` / `RED`), First-Pass Yield (`FPY`), Rework Labor Minutes, and Cost of Poor Quality (`COPQ`) linked directly to `booking_id`, `pet_id`, and `invoice_id`.
* **Automated Multi-Silo Summaries (`scripts/generate_silo_summaries.py`):** Parses daily operational logs to generate three tailored views without manual re-typing:
  1. **1. Manager: Checkout (Live Operations & Handoff Holds):** Isolates active `YELLOW` and `RED` holds with assigned owners and clearance ETAs.
  2. **2. Manager: Rubric:** Flags customer-facing turnaround delays and live progress cutoff alerts.
  3. **3. Senior: Executive Leadership (SOR Rollup):** Summarizes throughput, FPY %, rework labor hours, and COPQ leakage alongside Situation-Options-Recommendation (SOR) escalation triggers.
* **Margin & Quality Governance View ([`sql/daily_ops_governance.sql`](sql/daily_ops_governance.sql)):** Joins `daily_ops_log` with `portfolio_service_billings` and `portfolio_pets` (`vw_daily_ops_financial_impact`) to measure net margin after rework and service-recovery credits.

---

</details>

</details>

<a id="04-repository-index"></a>
<details>
<summary><strong>04. Repository Index & Data Dictionary</strong> <em>(Click to expand)</em></summary>

| Entity Folder | Field Specifications | Governance & Visibility Matrix | Illinois Regulatory & QA Rules |
| :--- | :--- | :--- | :--- |
| **`clients/`** (`core.clients`) | [01_field_specifications.md](clients/01_field_specifications.md) | [02_governance_visibility_matrix.md](clients/02_governance_visibility_matrix.md) | [03_illinois_qa_rules.md](clients/03_illinois_qa_rules.md) |
| **`pets/`** (`core.pets`) | [01_field_specifications.md](pets/01_field_specifications.md) | [02_governance_visibility_matrix.md](pets/02_governance_visibility_matrix.md) | [03_illinois_qa_rules.md](pets/03_illinois_qa_rules.md) |
| **`service_bookings/`** (`core.service_bookings`) | [01_field_specifications.md](service_bookings/01_field_specifications.md) | [02_governance_visibility_matrix.md](service_bookings/02_governance_visibility_matrix.md) | [03_illinois_qa_rules.md](service_bookings/03_illinois_qa_rules.md) |
| **`service_billings/`** (`core.service_billings`) | [01_field_specifications.md](service_billings/01_field_specifications.md) | [02_governance_visibility_matrix.md](service_billings/02_governance_visibility_matrix.md) | [03_illinois_qa_rules.md](service_billings/03_illinois_qa_rules.md) |
| **`facility_play_blocks`** (SQL) | [05_facility_play_blocks.sql](sql/05_facility_play_blocks.sql) | Layer 1 (`block_slot_id`) & Layer 4 Shift Handoff | Day-of-week play-yard rotation & `max_pet_capacity` caps |
| **`deliverables/`** (Operations) | [facility_layout_and_capacity_proposal.md](deliverables/facility_layout_and_capacity_proposal.md) | `store_manager` Oversight & Biosecurity Zoning | `3,500 sq. ft.` spatial plan, materials & supply buffer |
| **`deliverables/`** (Year 2 Growth) | [year_2_loyalty_and_growth_proposal.md](deliverables/year_2_loyalty_and_growth_proposal.md) | `vw_multi_pet_households` LTV & Tiered Rebates | Statistical hypothesis tests & Gold/Platinum ROI model |
| **`deliverables/`** (Shift Runbook) | [peak_day_shift_operations_runbook.md](deliverables/peak_day_shift_operations_runbook.md) | `store_manager` & `Layer 4` Holiday SOP | Peak-day time-blocked staffing, QA gates & labor margin |

---

<a id="03-data-governance-qa"></a>
<details>
<summary><strong>03. 4-Layer Data Governance & Illinois Regulatory QA</strong> <em>(Click to expand)</em></summary>

All three core tables enforce a unified **4-layer security boundary model** so public web traffic, email marketing, logged-in pet owners, and internal facility staff only access data authorized for their role:

```mermaid
flowchart LR
    subgraph CORE["Core Normalized Tables (PostgreSQL)"]
        C["<b>clients</b><br/>PK: client_id<br/>email, newsletter_opt_in<br/>emergency_agent_*"]
        P["<b>pets</b><br/>PK: pet_id | FK: client_id<br/>public_display_token<br/>rabies_exp_date, group_consent"]
        B["<b>service_bookings</b><br/>PK: booking_id | FK: pet_id<br/>block_slot_id, station_id<br/>scheduled_checkin/out"]
        C -->|1:N| P
        P -->|1:N| B
    end

    subgraph VIEWS["4-Layer Governance Views"]
        V1["<b>Layer 1: vw_public_calendar</b><br/>Zero PII / Tokenized Slots"]
        V2["<b>Layer 2: vw_marketing_audience</b><br/>Gate: newsletter_opt_in = TRUE"]
        V3["<b>Layer 3: vw_owner_portal_self</b><br/>Gate: RLS (auth.uid = client_id)"]
        V4["<b>Layer 4: vw_staff_compliance_ops</b><br/>Gate: IL 8 Ill. Adm. Code Part 25"]
    end

    B --> V1
    P --> V1
    C --> V2
    P --> V2
    C --> V3
    P --> V3
    B --> V3
    C --> V4
    P --> V4
    B --> V4
F --> V4
```

### Shared Governance Standards Across All Tables
1. **Primary & Foreign Key Isolation:** System identifiers (`client_id`, `pet_id`, `booking_id`) are hidden from public web views (`Layer 1`), restricted to authenticated self-queries via Row-Level Security (`Layer 3`), and fully exposed only to authorized staff/auditors (`Layer 4`).
2. **Consent-Gated Exposure:** Boolean consent flags (`newsletter_opt_in` in `clients`, `photo_social_consent` in `pets`) act strictly as `WHERE` / `CASE` filter gates rather than raw public display fields.
3. **Confidentiality & Data Minimization:** Raw payment credentials, government IDs, plaintext passwords, and subjective client remarks are strictly excluded from all tables.

---

### Cross-Table Illinois Regulatory QA Joins (`Layer 4`)

While single-table checks live in each folder's `03_illinois_qa_rules.md` file, the QA pipeline runs four cross-table join validations before approving bookings for facility operations:

| Audit Rule ID | Joined Tables | Illinois Statute / Standard | Validation Logic |
| :--- | :--- | :--- | :--- |
| **`XCHK_IL_RABIES_AT_CHECKIN`** | `service_bookings` ⋈ `pets` | Illinois Animal Control Act | Flags bookings where `pets.rabies_exp_date < DATE(service_bookings.scheduled_checkin)`. |
| **`XCHK_IL_GROUP_CONSENT`** | `service_bookings` ⋈ `pets` | `8 Ill. Adm. Code § 25.120` | Flags bookings in `facility_zone = 'Group Daycare'` where `pets.group_housing_consent = FALSE`. |
| **`XCHK_IL_EMERGENCY_AGENT`** | `service_bookings` ⋈ `clients` | `8 Ill. Adm. Code § 25.120` | Flags active stays where `clients.emergency_agent_phone IS NULL` or equals `clients.primary_phone`. |
| **`XCHK_FACILITY_ENCLOSURE_CAP`** | `service_bookings` ⋈ `pets` | Facility Safety / Capacity | Flags dogs with `pets.weight_lbs > 25.0` assigned to small enclosures (`station_id = 'RUN-SM-01'`). |

</details>

</details>
<a id="05-pipeline-validation"></a>
<details>
<summary><strong>05. Pipeline Validation & Database Architecture Proof</strong> <em>(Click to expand)</em></summary>

### Governance KPI Snapshot

Validated across a synthetic relational dataset generated via Python (`Faker`) and governed in PostgreSQL (Supabase):

| Governance Metric | Count | SQL Validation Layer | Operational Purpose |
| :--- | :---: | :--- | :--- |
| **Active Client Profiles** | **120** | `core.clients` (`archived_at IS NULL`) | Enforces soft-delete lifecycle retention (`ON DELETE RESTRICT`). |
| **Active Pet Profiles** | **190** | `core.pets` (`archived_at IS NULL`) | Maintains 1:N relational integrity (`fk_pets_client`). |
| **Total Service Bookings** | **300** | `core.service_bookings` | Audit-locked transactional ledger (`fk_bookings_client`, `fk_bookings_pet`). |
| **Cancelled / No-Show Bookings** | **18** | `core.service_bookings` | Retained in ledger for auditability; excluded from active views. |
| **Active Shift Handoffs** | **282** | `vw_active_shift_handoff` | Filtered daily board (`archived_at IS NULL`, active statuses). |
| **Vaccine Compliance Flags** | **8** | `vw_vaccine_compliance_audit` | Proactively blocks check-ins with expired/missing rabies or distemper records. |
| **High-Care & Med Alerts** | **250** | `vw_medication_and_handling_alerts` | Surfaces active medication schedules and special handling notes for shift handoffs. |
| **Orphan / Integrity Errors** | **0** | `04_qa_audit_queries.sql` | Confirms 100% referential integrity across all parent-child joins. |

![QA KPI Snapshot](diagrams/08_qa_kpi_snapshot.png)

### Database Architecture & Operational View Proof

### Relational Schema & Foreign Key Enforcement (Supabase ERD)
![Supabase Schema ERD](diagrams/01_supabase_schema_erd.png)

### Governance Views & Regulatory Exception Queues
* **Active Shift Handoff (`vw_active_shift_handoff`):** Unified daily board filtering out soft-deleted profiles.
  ![Active Shift Handoff View](diagrams/02_vw_active_shift_handoff.png)
* **Vaccine Compliance Audit (`vw_vaccine_compliance_audit`):** Automated check-in gate flagging expired rabies and unverified distemper records.
  ![Vaccine Compliance Audit View](diagrams/03_vw_vaccine_compliance_audit.png)
* **Medication & Special Handling Alerts (`vw_medication_and_handling_alerts`):** Isolates active medication routes and disability/safety protocols.
  ![Medication and Handling Alerts View](diagrams/04_vw_medication_and_handling_alerts.png)

</details>

<a id="06-statistical-analytics"></a>
<details>
<summary><strong>06. Statistical Operating Markers, Floor Plan & 2027 Revenue Forecast</strong> <em>(Click to expand)</em></summary>

* **Key Statistical Findings:** Point-biserial correlation confirms smaller/lighter pets (`<= 25 lbs`) carry a statistically significant higher density of medication and mobility/handling alerts (**`r = -0.236, p < 0.0001`**), validating our dedicated `Yard A` small/senior capacity cap (`max_pet_capacity = 8`). Chi-square testing shows attrition (`18` cancelled/no-show bookings) is independent of facility zone (**`chi2 = 1.829, p = 0.6087`**).

Generated via [`scripts/analyze_operations_kpis.py`](scripts/analyze_operations_kpis.py) (`pandas`, `scipy.stats`, `matplotlib`) to guide daily staffing allocations, reduce preventable attrition, and provide **Store Manager (`store_manager`)** and external veterinary/sponsor partners with zero-PII population insights (`vw_partner_population_insights`).

* **Weekly Operational Load & High-Care Density:** Tracks active stays (`n = 282`) segmented by standard care vs. active medication/disability protocols across Monday–Sunday to align shift ratios and day-of-week play-yard rotations (`facility_play_blocks`).
  ![Weekly Operational Load](diagrams/09_weekly_operational_load.png)
* **Operational Attrition Root-Cause Breakdown:** Quantifies the `18` `Cancelled` and `No-Show` stays retained in `core.service_bookings`, distinguishing unavoidable schedule/illness changes from preventable expired-vaccine cancellations.
  ![Operational Attrition Analysis](diagrams/10_attrition_root_causes.png)
* **Zero-PII Partner & Sponsor Population Snapshot:** Aggregates active pet profiles (`n = 190`) by **weight tier** (`<= 25 lbs`, `26–60 lbs`, `> 60 lbs`) and **life stage** (`Puppy < 1 yr`, `Adult 1–7 yrs`, `Senior > 7 yrs`) to support external nutrition, wellness, and veterinary partnerships alongside our [3,500 Sq. Ft. Facility Layout & Supply Chain Proposal](deliverables/facility_layout_and_capacity_proposal.md).
  ![Partner Population Tiers](diagrams/11_partner_population_tiers.png)
* **3,500 Sq. Ft. Facility Floor Plan & Holiday Max-Capacity Blueprint:** Translates the 3×3 cohort snapshot and statistical care-density markers into biosecurity-zoned play yards (`Yard A`–`C`, Puppy Pen) and a 50-unit holiday boarding layout (`577.5` net enclosure sq. ft. + `322.5` sq. ft. sanitation aisles) generated via [`scripts/build_floorplan_blueprint.py`](scripts/build_floorplan_blueprint.py).
  ![3,500 Sq. Ft. Facility Floor Plan Blueprint](diagrams/12_facility_floorplan_blueprint.png)
* **2026 Annual Revenue Seasonality & Service Mix (`vw_annual_revenue_summary`):** Models 12 months of Chicago-market billing transactions (`portfolio_service_billings.csv`) generated via [`scripts/generate_service_billings.py`](scripts/generate_service_billings.py) and visualized via [`scripts/analyze_annual_billings.py`](scripts/analyze_annual_billings.py), capturing summer and Thanksgiving/December boarding peaks.
  ![2026 Monthly Revenue Seasonality](diagrams/13_monthly_revenue_seasonality.png)
* **Net Revenue by Pet Weight Tier, Holiday Lift & Care Add-Ons:** Segments realized 2026 revenue across Small (`<= 25 lbs`), Medium (`26–60 lbs`), and Large (`> 60 lbs`) cohorts alongside holiday surcharges, medication administration, and finicky-pet nutrition toppers.
  ![2026 Revenue by Cohort and Service](diagrams/14_revenue_by_cohort_and_service.png)
* **Year 2 Multi-Pet Household Loyalty & Family Boarding ROI (`vw_multi_pet_households`):** Evaluates statistical LTV lift across multi-pet households (`2+` pets) via Welch's t-test, Mann-Whitney U, and Spearman rank correlation (`scripts/analyze_year2_loyalty_budget.py`) to size a self-funding 10% Gold / 15% Platinum family boarding discount in [Year 2 Multi-Pet Loyalty & Growth Proposal](deliverables/year_2_loyalty_and_growth_proposal.md).
  ![Year 2 Loyalty ROI Model](diagrams/15_year2_loyalty_roi_model.png)
* **2026 vs. 2027 YoY Revenue Forecast & 50-Pet Capacity Stress Test (`portfolio_service_billings_2027_projected.csv`):** Benchmarks 2026 baseline actuals (`$307,437.99`) against 2027 loyalty-adjusted projections (`$318,619.50`, `+3.6% YoY`) via Difference-in-Differences testing (`+$152.46/household, p = 0.0330`) and daily boarding occupancy stress testing (`21 / 50` peak cap) via [`scripts/forecast_year2_billings.py`](scripts/forecast_year2_billings.py).
  ![2026 vs. 2027 Growth Forecast](diagrams/16_yoy_2026_vs_2027_growth_forecast.png)

---

</details>