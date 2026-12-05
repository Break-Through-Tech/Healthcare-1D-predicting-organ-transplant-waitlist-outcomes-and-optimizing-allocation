# Predicting Organ Transplant Wait List Outcomes and Optimizing Allocation

### 👥 **Team Members**

| Name                | GitHub Handle                                                      | Contribution |
|---------------------|--------------------------------------------------------------------|--------------|
| Abdullah Ismail     | [@25abdullah](https://github.com/25abdullah)                       | model creation and logistic regression |
| Afra Ibnat          | [@afraibnat](https://github.com/afraibnat)                         | encoding and normalizing data |
| Catherine Markowska | [@CatherineMarkowska](https://github.com/CatherineMarkowska)       | hyperparameter tuning, train/test/split, outlier removal| 
| James Diega         | [@jdiega13](https://github.com/jdiega13)                           | cox model    |

---

## 🎯 Project Highlights
- Built and compared Logistic Regression, Random Forest, and XGBoost classifiers, plus an XGBoost Cox survival model, to predict (1) whether a kidney transplant candidate has an adverse event (dies or is removed as too sick) within 1,200 days of listing and (2) how fast candidates are likely to be transplanted.
- Best classifier (XGBoost with engineered features and isotonic calibration): ROC-AUC 0.706, PR-AUC 0.233, and Brier score 0.101 on the main cohort (408,167 patients). On the narrower sensitivity cohort it reached ROC-AUC 0.795, PR-AUC 0.708, and Brier 0.170, meeting those three project targets. The survival model reached a C-index of 0.743 (target 0.72).
- Competing-risks analysis shows that by year 3 on the list about 48% of candidates are transplanted and about 13% die or become too sick, and that blood type O candidates have a markedly lower chance of transplant (43% vs 54%) for MediMate Foundation to consider when planning allocation.
- Used SHAP explainability and a subgroup fairness audit (gender and race/ethnicity) to check that predictions are driven by clinically sensible features and do not perform much worse for any group.
- Prevented data leakage by removing every post-outcome column, scaling on training data only, and building a landmark cohort so that patients who are still waiting are not mislabeled as "no event".

## 👩🏽‍💻 Setup and Installation
```
git clone https://github.com/Break-Through-Tech/Healthcare-1D-predicting-organ-transplant-waitlist-outcomes-and-optimizing-allocation.git
pip install -r requirements.txt
```
Run `jupyter lab` in the project root, and a window will pop up in your browser where you can run the notebooks.

**Data access.** The OPTN extract is restricted and is not stored in this repo. Download `kidney_waitlist_analytic.csv.gz` from the Drive link in the fellows data-access email and place it at `data/restricted/kidney_waitlist_analytic.csv.gz`. Files generated in `data/processed/` are derived from restricted data and are not committed.

**Packages.** In addition to pandas, NumPy, and scikit-learn, the modeling notebooks need `xgboost`, `shap`, `lifelines`, and `matplotlib`. Make sure they are in `requirements.txt`.

**Notebooks, in order**
1. `notebooks/outliers.ipynb`: cleaning
2. `notebooks/encoding-scaling-cells.ipynb`: feature engineering and encoding
3. `notebooks/traintestsplit.ipynb`: general train/test split
4. `notebooks/logistic-regression.ipynb`: baseline classifier
5. `notebooks/xbg-rf-model-base.ipynb`: first Random Forest and XGBoost baselines
6. `notebooks/hyperparameter-tuning.ipynb`: tuning, calibration, and SHAP for all three classifiers
7. `notebooks/refined_model.ipynb`: refined XGBoost classifier, Cox survival model, SHAP, and fairness audit
8. `notebooks/cox_c-index_models.ipynb`: Cox wait-time model across cohorts and competing-risks analysis

`notebooks/feature-analysis.ipynb` holds the correlation exploration.

## 🏗️ Project Overview
The company providing this challenge is MediMate foundation, a California 501(c)(3) nonprofit focused on improving healthcare outcomes through advanced analytics and predictive modeling. The challenge they have given us involves working on kidney transplant datasets to create models that can aid in effectively distributing available donated organs.

This could be significant to the real world, as it would ensure that kidneys are matched to those who need and would benefit from it most. A doctor's expertise along with data-backed predictive modeling could create a better process for kidney donation recipients.

Not only does this project have real-world potential, but it will give us the hard and soft skills needed to succeed in future ML jobs. This challenge project involves the entire pipeline from EDA to deployment and is built by a team much like what would be encountered in a real job.

## 📊 Data Exploration
**Dataset.** A restricted OPTN kidney waitlist extract (`kidney_waitlist_analytic.csv.gz`) with 494,862 patient records and 38 columns, covering listings from 2015 onward. Columns are numeric or text and include demographics, blood type, listing status, functional status, dialysis history, region, listing center, and the outcome fields `outcome`, `event_adverse`, `event_transplant`, `censored`, and `days_to_event`.

**Outcome mix (after cleaning, 494,803 rows).** Transplanted 234,429; still waiting 103,300; removed administratively 45,331; transplanted elsewhere 37,243; removed too sick 35,219; died 34,466; unknown 4,815.

**Preprocessing**
- Removed 59 rows with impossible dates (transplant or removal before listing).
- Dropped columns that are only filled in after the outcome (transplant date, donor ID, post-transplant status, removal reason, and similar) to prevent leakage.
- Filled missing `BMI_TCR` and `INIT_CPRA` with the median and added an `INIT_CPRA_MISSING` flag. `BMI_TCR` was winsorized (one entry was over 430,000, a data-entry error).
- Decoded `FUNC_STAT_TCR` into a functional scale category (Karnofsky, Lansky, ADL independent, not applicable, unknown) and a 0 to 100 percentage, with a missing flag.
- Built dialysis duration from dialysis start and listing dates (negative values clipped to 0, with a `DIALYSIS_AFTER_LISTING` flag), an age-by-dialysis interaction, and a policy-era feature split at the March 2021 allocation policy change.
- One-hot encoded categorical columns, and standardized numeric columns using the training set only.

**Insights and challenges**
- Several columns have heavy missingness (for example `A2A2B_ELIGIBILITY` is missing for about 456,000 rows, `INIT_CPRA` for about 143,000, and `DIALYSIS_DATE` for about 134,000).
- Censoring is a major issue: about 38% of post-2021 listings have no observed outcome yet, versus about 3% for 2015 to 2021. Adverse event rates therefore look very different by era (about 20% vs 8.5%), which reflects follow-up time and should not be read as a policy effect.
- A censored patient labeled `event_adverse = 0` means "not observed yet", not "never happened". We handled this with a 1,200-day landmark cohort (below) for classification and with survival methods for time-to-transplant.
- Early encoded files only contained transplanted patients (230,755 rows), which made adverse events almost nonexistent. Regenerating from the full cleaned file fixed this.

<!-- Add plots here, for example: ![Correlation with event_adverse](images/correlation.png) -->

## 🧠 Model Development
**Cohorts and target.** The target is an adverse event within 1,200 days of listing.
- **Main cohort:** keeps patients observed for at least 1,200 days, patients with an adverse event, and patients who left the list for a known non-adverse reason (transplanted, transplanted elsewhere, removed administratively). Patients still waiting or with an unknown outcome are dropped. This gives **408,167 patients with a 12.2% adverse rate**.
- **Sensitivity cohort:** only patients observed for 1,200 days or with an adverse event, which asks who deteriorates among those who must keep waiting. This gives **138,611 patients with a 36.0% adverse rate**. Its metrics look stronger partly because the base rate is about three times higher.

**Models**
- **Logistic Regression** baseline with odds ratios for interpretation.
- **Early Random Forest and XGBoost baselines** using class weighting. These reached ROC-AUC 0.72 to 0.73 on the all-patient target (14.1% adverse) and 0.76 at a 1,300-day landmark, but class weighting distorted predicted probabilities (Brier 0.19 to 0.21).
- **Tuned Random Forest and XGBoost** on the same features as logistic regression, without class weights.
- **Refined XGBoost classifier** with additional features (decoded 0 to 100 functional score, high-CPRA, extreme-BMI, and inactive-status flags, blood type O and B bottleneck flags, an age-by-dialysis interaction, and a smoothed target encoding of listing center fit on training data only), partial class weighting, and isotonic calibration on a separate calibration split.
- **XGBoost Cox survival model** on the full waitlist to rank candidates by how quickly they are likely to be transplanted.
- **Aalen-Johansen competing-risks estimates** for transplant vs adverse exit over time.

**Training setup.** 80/20 train/test split stratified on the target, `random_state=42` (the refined model further splits off a 10% calibration set). Numeric features are scaled on the training set only. All outcome columns are excluded as leakage.

**Hyperparameter tuning.** GridSearchCV (3-fold, scored on PR-AUC) on a stratified 100,000-row sample, in two rounds. The second round widened settings where the best values sat at the edge of the first grid.

| Model | Final grid | Best settings |
| --- | --- | --- |
| Logistic Regression | `C`: 0.1, 1, 10 | `C = 1` |
| Random Forest | `max_depth`: 12, 16, 20; `min_samples_leaf`: 10, 25, 50 | depth 16, leaf 10 |
| XGBoost | `max_depth`: 4, 5, 6; `min_child_weight`: 1, 5, 10 | depth 4, child weight 5 |

Winners were chosen on cross-validation score, never on the test set.

## 📈 Results & Key Findings
**Classification, main cohort (408,167 patients, 12.2% adverse)**

| Model | ROC-AUC | PR-AUC | Brier | Top-decile lift |
| --- | --- | --- | --- | --- |
| Logistic Regression | 0.678 | 0.208 | 0.103 | 2.04 |
| Random Forest (tuned) | 0.690 | 0.220 | 0.102 | 2.15 |
| XGBoost (tuned) | 0.692 | 0.221 | 0.102 | 2.16 |
| **XGBoost (refined, calibrated)** | **0.706** | **0.233** | **0.101** | **2.33** |
| *Project target* | ≥ 0.78 | ≥ 0.65 | ≤ 0.18 | ≥ 2.5 |

**Classification, sensitivity cohort (138,611 patients, 36.0% adverse)**

| Model | ROC-AUC | PR-AUC | Brier | Top-decile lift |
| --- | --- | --- | --- | --- |
| Logistic Regression | 0.753 | 0.634 | 0.188 | 2.14 |
| XGBoost (refined, calibrated) | 0.795 | 0.708 | 0.170 | 2.46 |
| *Project target* | ≥ 0.78 | ≥ 0.65 | ≤ 0.18 | ≥ 2.5 |

- On the main cohort, every model improves on logistic regression only modestly, and only the Brier target is met (and it only slightly beats guessing the average, 0.107). Feature engineering and calibration helped more than tuning alone (about +0.014 ROC-AUC over the tuned XGBoost).
- On the sensitivity cohort the refined model meets the ROC-AUC, PR-AUC, and Brier targets and just misses lift (2.46 vs 2.5). These scores are not directly comparable with the main cohort because the base rate is three times higher.
- Calibration curves for the tuned models sit close to the diagonal, so predicted risks match observed adverse-event rates.

**Time to transplant (survival)**
- The XGBoost Cox model on the full waitlist reached a **C-index of 0.743**, above the 0.72 target. An earlier Cox model with fewer features reached 0.716 on the full waitlist and 0.719 on the main cohort, and 0.635 on the sensitivity cohort, so wait-time models work best trained on all patients.
- Patients grouped by predicted speed show clearly different outcomes: the fast tier had a 67% transplant rate and a median observed wait of 175 days, versus 30% and 848 days for the slow tier.

**Competing risks (transplant vs adverse exit)**

| Time on list | Transplanted | Died / too sick | Still waiting / other |
| --- | --- | --- | --- |
| 1 year | 30.2% | 3.8% | 66.0% |
| 2 years | 40.7% | 8.3% | 51.0% |
| 3 years | 48.2% | 12.7% | 39.1% |
| 4 years | 54.2% | 16.7% | 29.2% |

At year 3, blood type O candidates were transplanted 42.6% of the time vs 53.6% for other blood types, with a slightly higher adverse rate (13.3% vs 12.2%).

**Explainability (SHAP on tuned XGBoost, 1,000 test patients)**
- Older age raises risk and better functional status lowers it. These are the two largest drivers.
- Inactive status at listing, blood types O and B, and region 4 also raise risk.
- Starting dialysis after listing and A2/A2B eligibility are associated with lower risk. These agree with the logistic regression odds ratios.
- Interpret with care: `POLICY_ERA_post_2021` likely reflects shorter follow-up and not a true policy effect, and blood type, region, and ethnicity effects likely reflect allocation rules and not patient health.

**Fairness audit (refined XGBoost, main cohort, overall ROC-AUC 0.706)**

| Group | ROC-AUC | Gap vs overall | Result |
| --- | --- | --- | --- |
| Female | 0.704 | -0.002 | Pass |
| Male | 0.706 | +0.000 | Pass |
| White | 0.714 | +0.008 | Pass |
| Black | 0.674 | -0.032 | Pass |
| Hispanic | 0.724 | +0.018 | Pass |
| Asian | 0.710 | +0.004 | Pass |
| American Indian | 0.678 | -0.028 | Pass |
| Pacific Islander | 0.774 | +0.068 | Flag |
| Multiracial | 0.691 | -0.015 | Pass |

Gender gaps are negligible. Black patients have the lowest AUC of the larger groups, and Pacific Islander patients are flagged as higher than average. Small subgroups give noisy AUC estimates, and confidence intervals have not yet been computed.

<!-- Add plots here, for example: ![Calibration](images/calibration.png) ![SHAP summary](images/shap_summary.png) -->

## 🚀 Next Steps
**Limitations**
- Discrimination on the main cohort is modest (ROC-AUC 0.706) and misses the ROC-AUC, PR-AUC, and lift targets.
- The 1,200-day landmark cohorts exclude patients with unknown outcomes and under-represent recent listings.
- The Cox model ranks patients well, but its individual wait-time probabilities do not match observed rates. For example, sampled patients showed only 0% to 3% chance of transplant by year 3, while competing-risks analysis shows about 48% of patients are transplanted by year 3.
- Blood type, region, ethnicity, and listing center may reflect allocation practices rather than patient health. `DIALYSIS_AFTER_LISTING` may use information that was not known at listing time.
- Fairness gaps are measured against the overall AUC with small subgroups and no confidence intervals.

**With more time**
- Fix the baseline hazard estimate so individual wait-time probabilities are calibrated.
- Add confidence intervals to the fairness audit, and compare gaps between groups.
- Rerun the models without `DIALYSIS_AFTER_LISTING` and with and without listing center to measure their effect.
- Run the hyperparameter search on the refined feature set with larger grids, including the number of trees.

**Other ideas.** Additional clinical or donor-side data, and a full competing-risks model that predicts transplant and adverse exit together for each patient.

## 📝 License
This project is licensed under the <license name> License. <Confirm with your Challenge Advisor before choosing.>

## 📄 References
https://github.com/baheldeepti/Kideny_Allocation_OPTN/blob/main/analysis/PAPER.md

## 🙏 Acknowledgements
Our appreciation lies with Beth Parnell for being both our Challenge Advisor and Coach, MediMate Foundation, and Break Through Tech.
