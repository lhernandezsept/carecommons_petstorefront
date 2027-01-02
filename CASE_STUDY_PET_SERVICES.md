# Case Study 2: Eliminating Unbilled Scope Creep & Schedule Rework via Automated Stage Cutoffs

**Module:** `2. Pet Services` (`Client View` / `Staff View` Milestone Tracker)  
**Core Artifacts:** `sql/service_progress_schema.sql` • `prototype/pet_progress_prototype.html` • `data/progress_samples/`  
**Governance Baseline:** `PRJ-104` • **8 Ill. Adm. Code § 25.120** (`ON DELETE RESTRICT` audit trail)

---

## 1. Risk & Cost Exposure
Ad-hoc mid-service client add-on requests and manual end-of-day updates create two silent margin leaks:
* **Unbilled Labor ("Scope Creep"):** Staff fulfill verbal or late add-on requests off-ledger without updating the active invoice.
* **Schedule Cascading Delays:** Late grooming or enrichment requests submitted during coat-drying or checkout stages disrupt floor turnaround SLAs.

---

## 2. Governance Control & Architecture
* **Audit-Locked Relational Schema (`sql/service_progress_schema.sql`):** Uses `ON DELETE RESTRICT` foreign keys and `vw_pet_active_progress` so every milestone update (`20% → 100%`) is permanently traceable.
* **Automated Stage Cutoff Engine (`DECLINED_CUTOFF`):** Evaluates live booking stage progression and automatically blocks disruptive add-ons once a stay passes Stage 3 (`60%`).
* **Real-Time Invoice Reconciliation:** Automatically appends approved add-on fees directly to the transaction ledger upon staff fulfillment.

---

## 3. Quantified ROI (Sanitized Dataset)
* **0% Unbilled Scope Creep:** Every approved mid-service add-on reconciles live to billing (e.g., **$52.00 → $74.00**), protecting gross margin per ticket.
* **Reduced Front-Desk Status Overhead:** Single-tap staff milestone logs automatically update client-facing progress bars, eliminating repetitive inbound status calls.
