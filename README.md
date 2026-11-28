# MERWACS reproduction (ML course project)

Team 3 (Ebrahim Mohamed, Mohamed Alabasy, Omar Hamza), Cairo University, Biomedical & Healthcare Data Engineering.

We reproduce Yoo et al. 2026, "MERWACS" (PLOS Digital Health 5(7): e0001486). The model is an XGBoost model with isotonic calibration that predicts reduced kidney health in adults aged 50+ from 12 non-invasive inputs. It is trained on NHANES 1988–2018.

| Metric (EKFC, test set) | Ours | Paper |
|---|---|---|
| ROCAUC | 0.696 (0.678–0.713) | 0.688 (0.672–0.705) |
| PRAUC | 0.557 | 0.549 |
| Brier | 0.203 | 0.205 |
| Calibration intercept / slope | −0.005 / 0.819 | −0.010 / 0.754 |

## Layout

- `Phase 2/`: the four notebooks (`01_cohort` → `04_evaluation`), a single combined notebook for Kaggle, `requirements.txt`, saved `outputs/`, and a README with run steps and the full gap analysis.
- `Dataset/`: dictionary files plus download steps for the raw Kaggle data (see `Dataset/README.md`).

## Quick start

```bash
pip install -r "Phase 2/requirements.txt"
# download the Kaggle data into Dataset/archive/ (see Dataset/README.md)
cd "Phase 2"
jupyter notebook   # run 01 → 04 in order
```

To run on Kaggle instead, upload `Phase 2/MERWACS_phase2_kaggle.ipynb` and add the dataset `nguyenvy/nhanes-19882018` as input.
