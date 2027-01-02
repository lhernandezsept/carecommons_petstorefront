# Case Study 3: Mitigating Fleet Liability & SLA Delays via Manifest Locks & Variance Testing

**Module:** `3. Van Route` (`Driver Dispatch` & `Statistical Sequence Validation`)  
**Core Artifacts:** `sql/07_transport_routing.sql` • `scripts/analyze_transport_sequence.py` • `diagrams/19_transport_sequence_validation.png`  
**Governance Baseline:** `PRJ-104` • **8 Ill. Adm. Code § 25.120** (`15-Minute Curbside SLA`)

---

## 1. Risk & Cost Exposure
* **Vehicle Over-Capacity Liability:** Unconstrained crate loading risks animal injury, thermal stress, and regulatory transport violations.
* **15-Minute SLA Delays:** Out-of-sequence neighborhood pickups across Chicago dispatch hubs cause missed arrival windows and wasted driver labor.
* **Unvalidated Cohort Ratios:** Assigning small/senior pets (`≤ 25 lbs`) without empirical care-density benchmarks risks understaffing high-acuity routes and pens.

---

## 2. Governance Control & Architecture
* **Pre-Departure Manifest Locks (`sql/07_transport_routing.sql`):** Enforces hard vehicle crate caps (`4/6 crates`) and sequential timestamp gates (`ARRIVED → PET_BOARDED → COMPLETED`) before dispatch release.
* **Statistical Variance & Cohort Validation (`scripts/analyze_transport_sequence.py`):** Audits planned vs. actual stop sequence adherence and runs Pearson correlation testing across facility cohorts.

---

## 3. Quantified ROI (Sanitized Dataset)
* **Zero Over-Capacity Dispatches:** Hard pre-departure crate locks prevent unsafe vehicle loading across neighborhood hub routes.
* **Statistically Validated Capacity Caps:** Proved smaller/senior cohorts carry significantly higher medication and mobility care density (**r = -0.236, p < 0.0001** across **n = 282 stays**), backing strict small-yard staffing caps.
