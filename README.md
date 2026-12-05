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
- Built classification models (Logistic Regression, Random Forest, and XGBoost) to predict whether a kidney transplant candidate will have an adverse event (death or removal from the list for being too sick) within 1,200 days of listing.
- Achieved a ROC-AUC of 0.692, PR-AUC of 0.221, and Brier score of 0.102 with a tuned XGBoost model, and showed the model is well calibrated, so predicted risks can be read as real probabilities, for MediMate Foundation.
- Generated explainability insights (SHAP) showing that age, functional status, listing status, blood type, and region drive predicted risk, and flagged which of these likely reflect allocation rules and should go through a fairness audit.
- Prevented data leakage by removing every post-outcome column, scaling on the training set only, and using a landmark cohort so patients who are still waiting are not mislabeled as "no event".

## 👩🏽‍💻 Setup and Installation
```
git clone https://github.com/Break-Through-Tech/Healthcare-1D-predicting-organ-transplant-waitlist-outcomes-and-optimizing-allocation.git
pip install -r requirements.txt
```
Run `jupyter lab` in the project root, and a window will pop up in your browser where you can run the notebooks.

**Data access.** The OPTN extract is restricted and is not stored in this repo. Download `kidney_waitlist_analytic.csv.gz` from the Drive link in the fellows data-access email and place it at `data/restricted/kidney_waitlist_analytic.csv.gz`. Files generated in `data/processed/` are not committed because they are derived from restricted data.

**Packages.** The modeling notebooks also need `scikit-learn`, `xgboost`, and `shap`. Make sure they are in `requirements.txt`.

**Notebook order.**
1. `notebooks/outliers.ipynb`: cleaning
2. `notebooks/encoding-scaling-cells.ipynb`: feature engineering and encoding
3. `notebooks/logistic-regression.ipynb`: baseline model
4. `notebooks/hyperparameter-tuning.ipynb`: model tuning, calibration, SHAP

`notebooks/traintestsplit.ipynb` and `notebooks/feature-analysis.ipynb` hold the general train/test split and feature correlation work.

## 🏗️ Project Overview
The company providing this challenge is MediMate foundation, a California 501(c)(3) nonprofit focused on improving healthcare outcomes through advanced analytics and predictive modeling. The challenge they have given us involves working on kidney transplant datasets to create models that can aid in effectively distributing available donated organs.

This could be significant to the real world, as it would ensure that kidneys are matched to those who need and would benefit from it most. A doctor's expertise along with data-backed predictive modeling could create a better process for kidney donation recipients.

Not only does this project have real-world potential, but it will give us the hard and soft skills needed to succeed in future ML jobs. This challenge project involves the entire pipeline from EDA to deployment and is built by a team much like what would be encountered in a real job.

## 📊 Data Exploration
**Dataset.** A restricted OPTN kidney waitlist extract (`kidney_waitlist_analytic.csv.gz`) with 494,862 patient records and 37 columns, covering listings from 2015 onward. Columns are numeric or text, and include demographics, blood type, listing status, functional status, dialysis history, region, and the outcome fields `outcome`, `event_adverse`, `event_transplant`, `censored`, and `days_to_event`.

**Outcome mix (after cleaning, 494,803 rows).** Transplanted 234,429; still waiting 103,300; removed administratively 45,331; transplanted elsewhere 37,243; removed too sick 35,219; died 34,466; unknown 4,815.

**Preprocessing**
- Removed 59 rows with impossible dates (transplant or removal before listing).
- Dropped columns that are only filled in after the outcome (transplant date, donor ID, post-transplant status, removal reason, and similar) to prevent leakage.
- Filled missing `BMI_TCR` and `INIT_CPRA` with the median and added an `INIT_CPRA_MISSING` flag. `BMI_TCR` was winsorized (one entry was over 430,000, a data-entry error).
- Decoded `FUNC_STAT_TCR` into a functional scale category (Karnofsky, Lansky, ADL independent, not applicable, unknown) and a percentage, with a missing flag.
- Built `DIALYSIS_DURATION` from dialysis start and listing dates (negative values clipped to 0, with a `DIALYSIS_AFTER_LISTING` flag), plus `AGE_DIALYSIS_INTERACTION` and a `POLICY_ERA` feature split at the March 2021 allocation policy change.
- One-hot encoded categorical columns, and standardized numeric columns using the training set only.

**Insights and challenges**
- Several columns have heavy missingness (for example `A2A2B_ELIGIBILITY` is missing for about 456,000 rows, `INIT_CPRA` for about 143,000 and `DIALYSIS_DATE` for about 134,000).
- Censoring is a major issue: about 38% of post-2021 listings have no observed outcome yet, versus about 3% in 2015 to 2021. Adverse event rates therefore look very different by era (about 20% vs 8.5%), which reflects follow-up time and should not be read as a policy effect.
- A censored patient labeled `event_adverse = 0` means "not observed yet", not "never happened". We handled this with a 1,200-day landmark cohort (below).
- Early versions of the encoded data only contained transplanted patients (230,755 rows), which made adverse events almost nonexistent. Regenerating from the full cleaned file fixed this.

<!-- Add plots here, for example: ![Correlation with event_adverse](images/correlation.png) -->

## 🧠 Model Development
**Target and cohort.** The target is an adverse event (died or removed too sick) within 1,200 days of listing. The main cohort keeps patients who were observed for at least 1,200 days, had an adverse event, or left the list for a known non-adverse reason (transplanted, transplanted elsewhere, removed administratively). Patients still waiting or with an unknown outcome before 1,200 days are dropped, since their label would be a guess. This gives **408,167 patients with a 12.2% adverse rate**. A narrower sensitivity cohort (138,611 patients, 36% adverse) was also run for logistic regression.

**Models.** Logistic Regression (baseline), Random Forest (200 trees), and XGBoost (300 rounds, learning rate 0.05). No class weights were used so predicted probabilities stay accurate for calibration and Brier score.

**Training setup.** 80/20 train/test split, stratified on the target, `random_state=42`, with numeric features scaled on the training set only. `DIALYSIS_DURATION_LOG` was excluded as a duplicate of `DIALYSIS_DURATION`, and all outcome columns were excluded as leakage.

**Hyperparameter tuning.** GridSearchCV (3-fold, scored on PR-AUC) on a stratified 100,000-row sample, in two rounds. The second round widened settings where the best values sat at the edge of the first grid:

| Model | Round 2 grid | Best settings |
| --- | --- | --- |
| Logistic Regression | `C`: 0.1, 1, 10 | `C = 1` |
| Random Forest | `max_depth`: 12, 16, 20; `min_samples_leaf`: 10, 25, 50 | depth 16, leaf 10 |
| XGBoost | `max_depth`: 4, 5, 6; `min_child_weight`: 1, 5, 10 | depth 4, child weight 5 |

The winner was chosen on cross-validation score, and the test set was never used to choose settings. Each best model was then retrained on all training data.

## 📈 Results & Key Findings
**Test-set performance (main cohort)**

| Model | ROC-AUC | PR-AUC | Brier | Top-decile lift |
| --- | --- | --- | --- | --- |
| Logistic Regression | 0.678 | 0.208 | 0.103 | 2.04 |
| Random Forest | 0.690 | 0.220 | 0.102 | 2.15 |
| **XGBoost** | **0.692** | **0.221** | **0.102** | **2.16** |
| *Project target* | ≥ 0.78 | ≥ 0.65 | ≤ 0.18 | ≥ 2.5 |

- XGBoost performed best, but only beats logistic regression by about 0.014 ROC-AUC.
- Only the Brier target is met, and it only slightly beats guessing the average (0.107). ROC-AUC, PR-AUC, and lift fall short, so the limit appears to be the information in the features and not the model settings.
- Calibration curves for all three models sit close to the diagonal, so predicted risks match observed rates and recalibration is not needed. No patient is predicted above about 27% risk.
- On the sensitivity cohort, logistic regression reached 0.753 ROC-AUC, 0.634 PR-AUC, and 0.188 Brier. The higher scores come mostly from the higher base rate (36%) and not from better prediction.

**Explainability (SHAP on XGBoost, 1,000 test patients)**
- Older age raises risk and better functional status lowers it. These are the two largest drivers.
- Inactive status at listing, blood types O and B, and region 4 also raise risk.
- Starting dialysis after listing and A2/A2B eligibility are associated with lower risk. These agree with the logistic regression odds ratios.
- Blood type, region, and ethnicity effects likely reflect allocation rules and not patient health.
- Interpret with care: `POLICY_ERA_post_2021` likely reflects shorter follow-up and not a true policy effect, `DIALYSIS_AFTER_LISTING` may use information that was not known at listing time, and `DIALYSIS_DURATION` has opposite effects in XGBoost and logistic regression.

**Fairness.** <fairness audit results pending: ROC-AUC by gender, ethnicity, region, and policy era, against the project target of a gap of 0.05 or less>

<!-- Add plots here, for example: ![Calibration](images/calibration.png) ![SHAP summary](images/shap_summary.png) -->

## 🚀 Next Steps
**Limitations**
- Discrimination is modest and misses the ROC-AUC, PR-AUC, and lift targets.
- The 1,200-day landmark cohort drops patients with unknown outcomes and may under-represent recent listings.
- Several features (blood type, region, ethnicity) may reflect allocation rules, and some (`DIALYSIS_AFTER_LISTING`) may not be known at listing time.
- Tuning ran on a 100,000-row sample with small grids.

**With more time**
- Complete the fairness audit and report subgroup performance gaps.
- Test removing `DIALYSIS_AFTER_LISTING` to measure its effect on performance.
- Add survival modeling (time-to-event) to use censored patients properly, instead of the landmark cutoff.
- Search larger grids, including the number of trees, and try features such as center-level information.

**Other ideas.** Additional clinical or donor-side data, and competing-risk methods that treat transplant and adverse events as separate outcomes.

## 📝 License
This project is licensed under the <license name> License. <Confirm with your Challenge Advisor before choosing.>

## 📄 References
https://github.com/baheldeepti/Kideny_Allocation_OPTN/blob/main/analysis/PAPER.md

## 🙏 Acknowledgements
Our appreciation lies with Beth Parnell for being both our Challenge Advisor and Coach, MediMate Foundation, and Break Through Tech.
