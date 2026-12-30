# Executive Decision Brief: Kirim Cepat Last-Mile On-Time Delivery (Q3 2026)

**To:** Head of Operations / VP of Logistics (Decision Owner)  
**From:** Data Analytics  
**Date:** December 2026  
**Subject:** Root-Cause Assessment of Q3 On-Time Delivery Drop & Recommended Action  

---

## 1. Executive Recommendation
**Act now—and target only Antar Jaya in Surabaya.**  
Surabaya's on-time delivery drop starting in **Week 8 (week of 20 July 2026)** is a statistically confirmed structural breakdown, not normal weekly variance. Management should **not** add city-wide fleet or replace all courier partners. Instead:
1. **Audit Antar Jaya's Surabaya hub/operations immediately** and place them on a formal SLA remediation plan.
2. **Temporarily reallocate Surabaya order volume** from Antar Jaya to **Kilat Express** and **Mitra Kirim** (both of which maintained ~70–75% on-time delivery in Surabaya throughout Q3) until Antar Jaya recovers above 70%.

---

## 2. Decision Ownership, Target Metric & Operational Definitions
* **Decision Owner:** Head of Operations / VP of Logistics (owns courier SLA governance, volume allocation, and fleet/partner contracts).
* **Primary Target Metric:** **Weekly On-Time Delivery Rate (%)** across operating cities and courier partners (1 June – 30 August 2026, 13 weeks; `n = 27,327` deduplicated orders).
* **Locked Analytical Definitions:**
  1. **On-Time Definition:** Order has a valid delivery scan and `actual_time <= promised_time` (`delay_min <= 0`, strict SLA with a 0-minute grace window).
  2. **Missing Delivery Scans (`actual_time` blank):** Counted as **not on time** in the primary KPI (an unconfirmed delivery cannot be credited as an SLA win) and monitored separately (`1.34%` overall, `367` orders). A scanned-only sensitivity check (`72.42%` vs. `71.45%` overall) confirms missing scans do not alter the findings.
  3. **Week Assignment:** Assigned by **`promised_time`** into Monday–Sunday calendar weeks starting **Monday, 1 June 2026** (Weeks 1–13), ensuring 100% order coverage aligned with customer SLA commitments.

---

## 3. Cost of Error Matrix
| Error Type | Scenario | Operational & Financial Consequence |
| :--- | :--- | :--- |
| **False Positive** *(Acting on noise)* | Treating normal weekly fluctuation or a one-off shock (e.g., Bandung Week 5) as a permanent partner failure | Unnecessary contract penalties, wasted fleet/onboarding costs, and disrupted courier capacity in healthy hubs. |
| **False Negative** *(Ignoring a real shift)* | Delaying intervention in Surabaya while waiting for more weeks of data | Ongoing SLA breaches on ~40%+ of Surabaya orders, rising customer complaints, refunds, and merchant churn. |

---

## 4. Key Evidence & Statistical Proof
* **Data Validation:** Cleaned the raw export (`27,387` rows -> `27,327` unique orders) by normalizing 14 `city` string variants into 4 cities, removing 50 exact duplicates, resolving 10 conflicting `order_id` pairs via latest scan timestamp, and flagging 20 out-of-bounds `distance_km` records (`<= 0` or `> 100` km).
* **Surabaya Control Chart (p-Chart, Weeks 1–7 Baseline $\bar{p} = 74.17\%$):** Surabaya's weekly on-time rate breached the $-3\sigma$ Lower Control Limit (~`68.5%`) for **all 6 consecutive weeks from Week 8 to Week 13** (`54.8%–58.7%`), confirming an out-of-control process shift.
* **Courier Isolation (Antar Jaya in Surabaya, Weeks 1–7 vs. Weeks 8–13):**
  * **On-Time Rate (Two-Proportion z-test):** Dropped from **75.79%** (`1,205/1,590`) to **34.95%** (`477/1,365`) — an effect size of **-40.84 percentage points** (`95% CI: [-44.13, -37.55] pp`, $z = -22.35, p < 0.0001$).
  * **Delivery Delay (Welch's t-test, scanned orders):** Slowed from a mean of **-20.79 min** (median `-20.0 min`) to **+10.48 min** (median `+11.0 min`) — an average slowdown of **+31.27 minutes** (`95% CI: [29.00, 33.53] min`, $t = 27.04, p < 0.0001$).
  * **Control Comparison:** In the same weeks, **Kilat Express** (`~74%`) and **Mitra Kirim** (`~70%`) in Surabaya remained stable.
* **Bandung Week 5 Anomaly (Ruled Out as Structural):** Bandung fell to `33.6%` in Week 5 across *all three* couriers simultaneously and immediately rebounded to `75.1%` in Week 6—consistent with a one-week local disruption rather than partner degradation.
