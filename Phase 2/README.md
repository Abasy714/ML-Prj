# Phase 2: Reproducing MERWACS (Yoo et al., PLOS Digital Health 2026)

Team 3 (Ebrahim Mohamed, Mohamed Alabasy, Omar Hamza), Cairo University

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order from this folder (`Phase 2/`). They read the Kaggle data from `../Dataset/archive/` and write everything to `outputs/`.

| Notebook | What it does | Time (4-core laptop) |
|---|---|---|
| `01_cohort.ipynb` | Loads NHANES 1988–2018 and applies the exclusions and the 3 candidate filters. Calibrates creatinine, computes 3 eGFR equations and the age/sex 2.5th-percentile outcome | ~1 min |
| `02_feature_selection.ipynb` | 70:30 stratified split, standardisation, Boruta with XGBoost importance for each outcome, then removes dietary variables | ~1 min |
| `03_models.ipynb` | RF, model-averaged NNET and XGBoost with 3×10-fold CV and random search. Adds the logistic regression and sensitivity models, isotonic calibration and the Youden cut-off | ~30 min |
| `04_evaluation.ipynb` | Test metrics with 1,000-bootstrap CIs, calibration intercept and slope, Fig 3 to Fig 6 (calibration, SHAP, LIME, decision curve), subgroups, sensitivity analyses and the comparison table | ~20 min |

The notebooks are saved with their outputs, and `outputs/` already holds the results of a full run, except `cohort.csv` (33 MB). Run notebook 1 once (about 1 minute) to create it. That run was fully deterministic: re-running notebook 3 reproduced the same models exactly. `models.joblib` was saved with scikit-learn 1.9 and xgboost 3.4. If loading it fails on another version, re-run notebook 3 first.

All random seeds are set in the **Paper settings** cell of each notebook (`SEED = 2026`, bootstrap seed 27, SHAP seed 123, as in the authors' code). `N_ITER` in notebook 3 controls how many random-search candidates are tried for each model.

## Gap analysis (why our numbers differ from the paper)

### Results: ours vs paper (internal test set)

| | Ours | Paper |
|---|---|---|
| Cohort size | 13,619 (same participants) | 13,619 |
| Candidate predictors | 112 (same list as the authors' published data) | "113" |
| Prevalence EKFC / CKD-EPI 2021 / 2009 | 35.3 / 26.1 / 28.1 % | 35.3 / 26.1 / 28.1 % |
| CV ROCAUC EKFC: XGBoost / NNET / RF | 0.700 / 0.702 / 0.669 | 0.700 / 0.699 / 0.686 |
| Test ROCAUC EKFC | 0.696 (0.678–0.713) | 0.688 (0.672–0.705) |
| Test ROCAUC CKD-EPI 2021 | 0.701 (0.684–0.719) | 0.699 (0.680–0.718) |
| Test ROCAUC CKD-EPI 2009 | 0.687 (0.668–0.706) | 0.684 (0.666–0.702) |
| PRAUC EKFC | 0.557 (0.528–0.584) | 0.549 (0.523–0.576) |
| Brier EKFC | 0.203 (0.198–0.209) | 0.205 (0.200–0.210) |
| Calibration intercept / slope EKFC | −0.005 / 0.819 | −0.010 / 0.754 |
| Youden cut-off EKFC | 0.358 | 0.352 |
| Logistic regression EKFC | 0.689 | 0.683 |
| + dietary predictors | 0.701 | 0.690 |
| − predictors unavailable in KNHANES | 0.681 | 0.686 |
| Decision curve: net benefit turns negative (screen-all / age / HTN rules / MERWACS) | 0.36 / 0.38 / 0.45 / 0.76 | ~0.35 / ~0.35 / ~0.50 / ~0.75 |
| Subgroup ROCAUC range | 0.59–0.75 (small groups widest) | 0.67–0.71 |

All of our test confidence intervals overlap the paper's.

### What matches exactly
- **Cohort and outcome.** We start from the raw Kaggle files. Then we exclude people under 50 and anyone taking systemic tacrolimus or cyclosporine, set refused / don't-know answers to missing, and keep complete cases. We apply the creatinine recalibration for NHANES III and 1999–2000, compute EKFC, CKD-EPI 2021 and CKD-EPI 2009, and use the age/sex 2.5th-percentile eGFR threshold or uACR ≥ 30. This gives the same 13,619 people and the same outcome counts as the authors' published file (`nhanes_final_kidney_reducedeGFR.rds` on their GitHub).
- **Eriksen thresholds.** The paper does not print the table. We took the values from the authors' published data (column `gfr_threshold_2.5`) and checked them row by row.

### Where and why we differ
1. **Language (R caret vs Python scikit-learn).** The paper used R 4.3.2 with caret, Boruta, xgboost and nnet. The algorithms are the same but the implementations differ. Random number generators also differ, so even with fixed seeds we cannot recreate their exact split, Boruta run or tuning path.
2. **Train/test split.** We use the same 70:30 split (9,534 / 4,085) stratified on the outcome, but different people end up in each set. The paper found a significant train/test difference in heart failure (p = 0.023). We found no significant differences.
3. **Candidate filter.** Applying the three stated filters (all cycles, non-lab, ≤ 20% missing) to the age-50+ cohort keeps all of the authors' variables plus 23 more. We drop those 23 explicitly (`NOT_IN_PAPER_LIST`) because they are absent from the authors' data: individual BP readings (replaced by their averages), administrative fields and aggregate dietary totals. The paper reports 113 candidates, but their own data has 112.
4. **Boruta.** We use BorutaPy with XGBoost gain importance, 5 boosting rounds (the R `getImpXgboost` default), p = 0.01 with Bonferroni, and 1,000 iterations. BorutaPy keeps no importance history, so `TentativeRoughFix` is re-estimated from 100 extra shadow runs. Boruta is random, so our sets differ a little from Fig 2. For example, for EKFC we confirm 12 non-dietary predictors (age, gender, ethnicity, SBP, arm circumference, weight, hypertension, diabetes, CHF, heart attack, stroke, household-reference age), while the paper's final model has 12 slightly different ones (for example upper arm length, pulse, BMI and DBP).
5. **Tuning.** caret's random search with adaptive resampling (a GLS filter) has no scikit-learn equivalent. We use `RandomizedSearchCV` with the same 3×10 repeated CV, caret's random-search ranges, and `N_ITER = 10` candidates per model. The paper does not report its tuneLength, and its supplementary table S6 with the final hyperparameters was not available to us.
6. **Model-averaged neural network.** caret `avNNet` is reproduced as 5 single-hidden-layer MLPs (logistic activation, L-BFGS, 100 iterations) with different seeds and averaged probabilities (`BaggingClassifier` with `bootstrap=False`).
7. **Metrics.** We follow the authors' code: ROCAUC, PRAUC and Brier come from the uncalibrated XGBoost output, and sensitivity, specificity and accuracy come from the calibrated probability ≥ the Youden cut-off. PRAUC is the trapezoidal area under the PR curve (yardstick `pr_auc`).
8. **SHAP.** We use the same design (2,000 training rows, 200 background rows, probability scale, seeds 123 and 1) but Python `shap.KernelExplainer` instead of R `kernelshap`.
9. **Not reproducible.** External validation on KNHANES 2021–2023 (Korea) cannot be repeated because that data needs separate registration and is not part of the paper's dataset. We also skipped the survey-weighted U.S. prevalence (31.7 / 22.0 / 25.7 %), which is descriptive only. For the "predictors unavailable in KNHANES" analysis, S1 Table was not available to us, so we assumed the two predictors are ethnicity (stated in the paper) and upper arm length.
