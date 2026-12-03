# A/B Test Report: Auto-fill Requisites on Utility Payments

**Experiment window:** 1–30 April 2024  
**Unit of randomization:** user (`user_id`)  
**Primary metric:** User-level CR 1→4 (share of unique users with ≥1 successful payment)  
**Control (A):** current form · **Treatment (B):** simplified auto-fill of requisites

---

## 1. Executive summary

Treatment **increased** user-level payment completion from **65.78%** (A, n=751) to **80.40%** (B, n=750).

| Metric | Value |
|---|---|
| Absolute difference | **+14.62 pp** |
| Relative uplift | **+22.2%** |
| Two-sample z-test (proportions) | z = 6.386, **p = 0.0000** |
| 95% Wilson CI, Group A | [62.31%, 69.08%] |
| 95% Wilson CI, Group B | [77.41%, 83.08%] |
| 95% Wald CI for (B − A) | [10.20, 19.05] pp |
| Chi-square 2×2 (robustness) | χ² = 40.780, p = 0.0000 |

**Decision: ROLLOUT.** User-level CR1→4 is statistically higher in treatment with a practically meaningful lift concentrated at the hypothesized step.

At attempt level (successful payments / Step-1 opens) CR moved from 49.81% to 64.40% (Δ +14.59 pp, p = 0.0000). Direction is consistent with the primary user-level metric.

---

## 2. Data integrity notes

**Raw files:** Users 1,504 rows; Payments 2,661 rows. No duplicate `user_id` or `payment_id`. Funnel timestamps are monotonically ordered; no skipped-step records.

### Records dropped or corrected

| Issue | Count | Action |
|---|---|---|
| Missing `group` (user 9001) | 1 user | Dropped (no payments attached) |
| Invalid age −5 (user 9002, A) | 1 user | Dropped (no payments) |
| Invalid age 150 (user 9003, B) | 1 user | Dropped (no payments) |
| Missing `city` (user 9004, A) | 1 user | **Kept** in overall + device metrics (has a completed payment); **excluded** from city segments |
| Payment without `user_id` (payment 99003, group A) | 1 payment | Dropped |
| Group mismatch (payment 99002, user 1010: Payments=B, Users=A) | 1 payment | **Corrected** to A using Users as assignment source of truth |

**Analysis sample:** 1,501 users (A=751, B=750), 2,660 payment attempts.

### Sample Ratio Mismatch (Chi-square goodness-of-fit, expected 50/50)

| Sample | n_A | n_B | χ² | p-value | SRM flag (p < 0.001) |
|---|---|---|---|---|---|
| Raw assigned users | 752 | 751 | 0.001 | 0.979 | No |
| Clean analysis users | 751 | 750 | 0.001 | 0.979 | No |

Traffic split is balanced. Assignment integrity is acceptable.

---

## 3. Funnel bottleneck analysis (attempt level)

Hypothesis: auto-fill reduces friction at **Step 2 (enter requisites)**.

| Step | Control A | Treatment B | Δ pp | Relative | p-value |
|---|---|---|---|---|---|
| 1 → 2 Requisites | 81.13% (1062/1309) | 88.38% (1194/1351) | +7.25 | +8.9% | 0.0000 |
| 2 → 3 Confirm | 71.47% | 80.40% | +8.93 | +12.5% | 0.0000 |
| 3 → 4 Success | 85.90% | 90.62% | +4.72 | +5.5% | 0.0023 |
| **1 → 4 Overall** | **49.81%** | **64.40%** | **+14.59** | **+29.3%** | **0.0000** |

Step **1→2** improved **+7.2 pp** (p = 1.9×10⁻⁷), confirming the auto-fill hypothesis at requisites entry. The **largest step-to-step gain is 2→3 (+8.9 pp)**: users who reach the filled form are also more likely to confirm, consistent with fewer incorrect or incomplete requisites. Step 3→4 still improves **+4.7 pp** (p = 0.002) and does **not** degrade, which reduces the risk that auto-fill writes wrong payment details.

![Funnel comparison](./assets/funnel-comparison.png)

![Conversion confidence intervals](./assets/conversion-ci.png)

---

## 4. Segment insights (user-level CR 1→4)

Subgroup tests are **exploratory** (no pre-registered multiplicity correction). Bonferroni threshold for 5 tests ≈ 0.01.

### Device

| Device | A CR | B CR | Δ pp | Rel. | p-value | n_A / n_B |
|---|---|---|---|---|---|---|
| Android | 64.62% | 79.95% | +15.33 | +23.7% | 0.0000 | 407/369 |
| iOS | 67.15% | 80.84% | +13.69 | +20.4% | 0.0000 | 344/381 |

### City

| City | A CR | B CR | Δ pp | Rel. | p-value | n_A / n_B |
|---|---|---|---|---|---|---|
| Moscow | 62.85% | 81.05% | +18.20 | +29.0% | 0.0000 | 288/306 |
| St. Petersburg | 68.56% | 84.42% | +15.87 | +23.1% | 0.0002 | 194/199 |
| Regions | 66.79% | 76.33% | +9.54 | +14.3% | 0.0170 | 268/245 |

Regions (p = 0.017) does not clear the Bonferroni threshold of ≈ 0.01; treat as directional.

![Segment breakdown](./assets/segment-breakdown.png)

---

## 5. Statistical method and assumptions

**Primary test:** two-sample z-test for independent proportions (unpooled alternative via `statsmodels.stats.proportion.proportions_ztest`), two-sided α = 0.05.

**Why this test:** the primary metric is a Bernoulli outcome at the **user** (randomization) unit — converted vs not. A t-test on a 0/1 mean is asymptotically equivalent; a Chi-square test of independence on the 2×2 table is reported as a check and yields the same conclusion (p = 0.0000).

**Assumptions checked:**

1. **Independence:** one assignment per `user_id`; no duplicate users. Multiple attempts are collapsed for the primary metric, so intra-user correlation does not inflate the user-level test.
2. **Random assignment / SRM:** chi-square GOF p = 0.979 — no SRM.
3. **Normal approximation:** all four cells np and n(1−p) ≥ 10: **True**.
4. **Attempt-level test is secondary:** users can contribute 1–4 attempts (mean ≈ 1.8). Attempt-level p-values are slightly anti-conservative if used as primary; they are used only to locate the funnel step.

Wilson intervals are used for group CRs (better coverage than Wald near the edges). Difference CI is Wald/unpooled.

---

## 6. Final decision, risks, next steps

### Decision: **ROLLOUT**

**Risk analysis**

- **Data:** anomalies are few and documented; SRM is clean. One recoded payment (user 1010) does not drive the result.
- **Novelty / learning:** April-only snapshot; no holdout after rollout is specified.
- **Heterogeneity:** if one platform or city is flat/negative, a full rollout still ships a weaker experience to that slice — review the segment table before 100% traffic.
- **Guardrails not in the file:** error rates, support tickets, payment amount, time-to-complete, and auto-fill *accuracy* (wrong requisites → failed Step 4) are unobserved. Step 3→4 did not degrade materially, which reduces that risk but does not eliminate it.
- **Multiple attempts:** treatment might increase retries rather than first-try success; user-level CR already credits any success.

**Product next steps**

1. If rolling out: ship to 100% with a 2-week monitoring plan on CR1→4, Step1→2, Step3→4, and auto-fill correction rate.
2. Instrument “auto-fill accepted vs edited” to confirm the mechanism.
3. If any segment is weak (especially iOS or a city with different utility providers), run a follow-up on that slice or gate the feature.
4. Do not use attempt-level CR as the launch KPI; keep user-level CR1→4.

*Reproduce with `py -3 analyze_ab_utilities.py`.*
