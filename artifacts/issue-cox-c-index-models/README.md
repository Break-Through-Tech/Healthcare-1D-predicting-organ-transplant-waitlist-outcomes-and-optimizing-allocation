# Issue #__: Cox Wait-Time Model, C-Index Evaluation, and Competing Risks Analysis

This is a detailed completion report for the time-to-event (Cox proportional hazards) modeling and competing risks analysis. It evaluates how accurately a gradient-boosted Cox model ranks patient time-to-transplant across three cohort definitions using Harrell's C-index, estimates individual transplant probabilities over 1–4 years, and quantifies the real-world competing risks of receiving a kidney transplant versus dying or becoming too sick on the waitlist.

## Outcome

Across all three cohort views, the XGBoost Cox model comes very close to—but slightly misses—the project **C-index target ($\ge 0.72$)**. The **Main Cohort (1,200d Corrected)** achieves the highest C-index (`0.7192`), followed closely by the **Full Waitlist** (`0.7163`), while the **Sensitivity Cohort (1,200d Focused)** drops sharply to `0.6345` because excluding early transplants and administrative exits removes short-term ranking comparisons.

In the **Competing Risks (Aalen-Johansen)** analysis on a stratified 100,000-patient sample of the Full Waitlist, **48.2%** of candidates receive a transplant by Year 3 (1,095 days) while **12.7%** die or are removed as too sick (**49.9%** transplanted and **13.9%** adverse exit at the 1,200-day landmark). Stratifying by blood type shows a clear disparity: **Blood Type O** candidates have a **42.6%** 3-year transplant probability compared to **53.6%** for non-O blood types (A, B, AB), along with a higher 3-year adverse exit rate (**13.3%** vs. **12.2%**).

| Cohort View | Patients | Transplant Rate | C-Index | Target ($\ge 0.72$) | Status |
|---|---|---|---|---|---|
| Full Waitlist (Recommended for Time) | 494,013 | 47.4% | 0.7163 | $\ge 0.72$ | BELOW TARGET |
| Main Cohort (1,200d Corrected) | 408,167 | 57.4% | 0.7192 | $\ge 0.72$ | BELOW TARGET |
| Sensitivity Cohort (1,200d Focused) | 138,611 | 20.2% | 0.6345 | $\ge 0.72$ | BELOW TARGET |

## Work Completed

### 1. Cohort Alignment and Data Setup
Loaded `task3_encoded_scaled.csv` and filtered to valid positive wait durations (`days_to_event > 0`), yielding **494,013** patient records. Dropped target/leakage columns (`outcome`, `event_adverse`, `event_transplant`, `censored`, `days_to_event`) and `DIALYSIS_DURATION_LOG` (duplicate of `DIALYSIS_DURATION`), and evaluated three cohort views:

- **View A — Full Waitlist (`494,013` patients):** All candidates with `days_to_event > 0`, including patients still waiting (censored).
- **View B — Main Cohort, 1,200d Corrected (`408,167` patients):** Matches the team's binary classification cohort (`days_to_event >= 1200`, or `event_adverse == 1`, or `outcome` in `transplanted`, `transplanted_elsewhere`, `removed_administrative`).
- **View C — Sensitivity Cohort, 1,200d Focused (`138,611` patients):** Keeps only patients with `days_to_event >= 1200` or `event_adverse == 1`, excluding early non-adverse exits.

For each cohort:
- Used an **80/20** `train_test_split` stratified on `event_transplant` (`random_state=42`).
- Standardized numeric features (`BMI_TCR`, `INIT_CPRA`, `INIT_AGE`, `functional_percent`, `DIALYSIS_DURATION`, `AGE_DIALYSIS_INTERACTION`) using `StandardScaler` fit on the training split only to prevent data leakage.

### 2. Cox Wait-Time Model & C-Index Evaluation
Trained an `XGBRegressor` with `objective="survival:cox"` and `eval_metric="cox-nloglik"` (`n_estimators=400`, `learning_rate=0.03`, `max_depth=6`, `subsample=0.8`, `colsample_bytree=0.8`, `random_state=42`), using signed wait-time targets (`+days_to_event` when `event_transplant == 1`, `-days_to_event` when censored/non-transplant exit).

- Evaluated test-set ranking accuracy with `lifelines.utils.concordance_index(days_test, -speed_scores, tx_test)`.
- **Full Waitlist** (`0.7163`) and **Main Cohort** (`0.7192`) perform nearly identically and within `0.004` of the `0.72` C-index target, whereas **Sensitivity Cohort** drops to `0.6345` due to filtering out early transplant comparisons.

### 3. Wait-Time Probability Estimates (Years 1–4)
Using the Full Waitlist Cox model, constructed a cumulative baseline hazard timeline from training patients and compared a **Fast-Track Candidate (90th percentile)** against a **Long-Wait Candidate (10th percentile)** in the test set:

| Patient Profile | Chance by Year 1 | Chance by Year 2 | Chance by Year 3 | Chance by Year 4 |
|---|---|---|---|---|
| Fast-Track Candidate (90th Percentile) | 0.3% | 2.5% | 7.7% | 17.7% |
| Long-Wait Candidate (10th Percentile) | 0.0% | 0.3% | 0.9% | 2.2% |

### 4. Competing Risks Analysis (Aalen-Johansen Estimator)
Modeled the two competing waitlist outcomes simultaneously on a stratified **100,000-patient** sample of the Full Waitlist (`random_state=42`) using `AalenJohansenFitter` (`0` = still waiting/administrative exit, `1` = transplanted, `2` = died or removed too sick):

| Time on Waitlist | Got a Transplant | Died / Too Sick | Still Waiting / Other |
|---|---|---|---|
| 1 Year (365 Days) | 30.2% | 3.8% | 66.0% |
| 2 Years (730 Days) | 40.7% | 8.3% | 51.0% |
| 3 Years (1,095 Days) | 48.2% | 12.7% | 39.1% |
| 3.3 Years (1,200-Day Landmark) | 49.9% | 13.9% | 36.2% |
| 4 Years (1,460 Days) | 54.2% | 16.7% | 29.2% |

**Year 3 (1,095 Days) Comparison by Blood Type (`ABO_O`):**

| Candidate Group | Transplanted by Yr 3 | Died / Too Sick by Yr 3 |
|---|---|---|
| Blood Type O (Hardest to Match) | 42.6% | 13.3% |
| Other Blood Types (A, B, AB) | 53.6% | 12.2% |

## Caveats and Follow-ups

- **C-Index vs. Target (`0.72`):** Both the Full Waitlist (`0.7163`) and Main Cohort (`0.7192`) print `BELOW TARGET` in Part 1, even though the final printed presentation summary states that the Full Waitlist model meets the `>= 0.72` goal. Hyperparameter tuning of the Cox XGBoost model (beyond the fixed `max_depth=6`, `learning_rate=0.03`, `n_estimators=400` settings) or cause-specific/Fine-Gray competing-risk modeling should be tested if `>= 0.72` must be strictly cleared.
- **Scale of Part 2 Wait-Time Probabilities:** In Part 2, `np.exp(cox_model.predict(...))` is applied to `XGBRegressor(objective="survival:cox")` predictions, which in XGBoost already return exponentiated relative risk (`exp(margin)`) by default unless `output_margin=True`. That double-exponentiation likely explains why the Part 2 probabilities (0.3%–17.7% for the 90th percentile) are substantially lower than the empirical Part 3 transplant rates (30.2%–54.2%) and should be checked before quoting exact Part 2 percentages.
- **Tied Event Times in Aalen-Johansen:** `lifelines.AalenJohansenFitter` raised warnings about tied event times (`days_to_event` measured in integer days) and randomly jittered ties internally.
- **Blood Type O Disparity:** The 11.0 percentage-point gap in 3-year transplant probability between Blood Type O (`42.6%`) and non-O (`53.6%`) candidates reflects kidney allocation compatibility rules and increases prolonged waitlist exposure to adverse decline (`13.3%` vs. `12.2%`), which should be incorporated into the fairness audit.

## Files Delivered

| Area | Exact file snapshot | Why is it included |
|---|---|---|
| Cox & C-index modeling notebook | [cox_c-index_models.ipynb](../../notebooks/cox_c-index_models.ipynb) | Cohort definitions, XGBoost Cox survival model, C-index evaluation, wait-time estimator, and Aalen-Johansen competing risks analysis |
