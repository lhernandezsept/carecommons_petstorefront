# Case Study: Reducing Cost of Poor Quality (COPQ) & Handoff Blind Spots via Single-Source Deviation Triage

**Module:** `4. Manager Console` (`1. Manager: Checkout` & `2. Manager: Rubric`)  
**Live Prototype:** [Launch Manager Console (`manager-queue_ops_escalation_hub.html`)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/manager-queue_ops_escalation_hub.html)  
**Core Artifacts:** `sql/daily_ops_governance.sql` • `scripts/generate_silo_summaries.py` • `data/daily_ops_log.csv`  
**Governance Baseline:** `PRJ-104` • **8 Ill. Adm. Code § 25.120** (`n = 190` active profiles • `n = 282` stays • `0` referential integrity errors)

---

## 1. Executive Summary & Risk Exposure

In high-velocity service operations, frontline disruptions—such as late check-ins, expired vaccination holds, medication schedule changes, and van route delays—rarely fail because staff ignore them. They fail in the **handoff gaps** between Floor Operations, Customer Support, and Leadership.

### Key Operational & Financial Exposures
* **Cross-Silo Handoff Blind Spots:** Frontline staff logged incidents in disparate shift notes, forcing managers to manually reconcile status across 3 feeder workflows (**1. Storefront Logistics**, **2. Pet Services**, and **3. Van Route**).
* **Hidden Cost of Poor Quality (COPQ):** Rework labor minutes, complimentary service adjustments, and missed SLA windows were absorbed into daily overhead without being attributed to specific `booking_id` or `invoice_id` records.
* **Delayed Escalation Triage:** Without standardized severity thresholds (`GREEN / YELLOW / RED`), critical compliance holds competed for attention alongside routine customer inquiries.

---

## 2. Hub-and-Spoke Governance Architecture

Instead of building separate reporting tools for each department, I designed a **Hub-and-Spoke governance architecture** anchored to a single, audit-locked operational log (`data/daily_ops_log.csv` + `sql/daily_ops_governance.sql`).

```text
[1. Storefront Logistics] ──(Zone Caps & Med Alerts)──┐
[2. Pet Services]         ──(Stage Delays & Holds)───┼──► [4. MANAGER CONSOLE]
[3. Van Route]            ──(Van ETAs & Crate Loads)─┘      ├─ 1. Manager: Checkout (Live Triage)
       ▲                                                    └─ 2. Manager: Rubric   (FPY & COPQ)
       └──────────────(Float Relief & Hold Clearances)───────────┘
```

### Dual-View Operational Design
1. **`1. Manager: Checkout` (Real-Time Operational Clearance):**
   * Consolidates active `RED` and `YELLOW` holds across all facility zones into a single triage queue.
   * Enables on-duty leads to log client outreach, waive or approve out-of-window variances, and trigger **Float Relief** back to floor staff in one click.
2. **`2. Manager: Rubric` (Executive Quality & Financial Telemetry):**
   * Aggregates operational log events into live **First-Pass Yield (FPY)**, rework labor minutes, and **Cost of Poor Quality (COPQ)** metrics (`vw_daily_ops_financial_impact`).
   * Automatically generates role-tailored summaries (`Frontline`, `QA/Compliance`, `Executive`) via `scripts/generate_silo_summaries.py` with **zero manual re-keying**.

---

## 3. Technical Controls & Relational Enforcement

To ensure audit readiness under **8 Ill. Adm. Code § 25.120**, every triage action is governed by strict relational and programmatic guardrails:

| Control Layer | Implementation | Risk / Cost Prevented |
| :--- | :--- | :--- |
| **Transaction-Level Attribution** | Foreign-key joins linking every deviation event (`log_id`) to `booking_id` and `invoice_id` (`sql/daily_ops_governance.sql`) | Eliminates untracked revenue leakage and ties rework labor directly to ticket margin. |
| **Automated Severity Gating** | Standardized `GREEN / YELLOW / RED` disposition rules with mandatory root-cause codes | Prevents high-risk compliance or safety holds from being closed without documented sign-off. |
| **Zero-Rekeying Silo Sync** | Python ETL script (`scripts/generate_silo_summaries.py`) transforming raw operational logs into 3 role-scoped views | Eliminates manual copy-paste reporting errors and saves supervisor administrative time. |
| **Live Disposition State Sync** | Event-driven UI state binding (`syncOwnerPulseOutput`) updating checkout readiness badges in real time | Ensures frontline and checkout desks never release a pet or close a shift with unresolved holds. |

---

## 4. Quantified Impact & Governance ROI (Sanitized Dataset)

Across the sanitized evaluation baseline (`n = 190` profiles; `n = 282` stays), the Manager Console demonstrated measurable improvements in compliance visibility and cost control:

* **100% COPQ & Rework Traceability:** Every rework event and variance disposition is attributed to an exact `booking_id` and `invoice_id`, exposing true net-margin impact.
* **Zero Referential Integrity Errors:** Enforced relational constraints across all feeder modules (`Storefront Logistics`, `Pet Services`, `Van Route`) and the central escalation log.
* **Proactive Compliance Interception:** Surfaced **8 expired/missing vaccine holds** and **250 medication/handling alerts** before check-in or checkout release.
* **Closed-Loop Floor Rebalancing:** Connected checkout hold clearance directly to **Float Board** relief dispatch, absorbing peak workload bursts without reactive overtime.

---

## 5. How to Inspect & Run Locally

1. **Explore the Live Interactive Console:** Open [Manager Console (`manager-queue_ops_escalation_hub.html`)](https://lhernandezsept.github.io/carecommons_petstorefront/prototype/manager-queue_ops_escalation_hub.html) and toggle between **`1. Manager: Checkout`** and **`2. Manager: Rubric`**.
2. **Inspect the Governance SQL:** Review `sql/daily_ops_governance.sql` for the `vw_daily_ops_financial_impact` and First-Pass Yield view definitions.
3. **Run the Python Summary Pipeline:**
   ```bash
   python3 scripts/generate_silo_summaries.py
   ```
