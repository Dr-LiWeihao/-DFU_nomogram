# Prognostic nomogram for 1-year mortality after admission for diabetic foot disease

Analysis code for: *A Prognostic Nomogram for 1-Year Mortality After Admission for Diabetic Foot
Disease: Development and External Evaluation* (submitted to *The International Journal of Lower
Extremity Wounds*).

The code develops a Cox model for death in hospital or within 1 year of discharge from a 48-hour
landmark among MIMIC-IV admissions for diabetic foot disease. It covers bootstrap stability
selection, internal test-set evaluation, external evaluation in eICU-CRD, secondary analyses, and an
exploratory amputation model.

## Data access
No data are included. Both databases require credentialed access through PhysioNet under the
PhysioNet Credentialed Health Data License, which does not permit redistribution:

- MIMIC-IV v3.1: https://physionet.org/content/mimiciv/3.1/
- eICU Collaborative Research Database v2.0: https://physionet.org/content/eicu-crd/2.0/

Do not commit derived files. `data/`, `results/`, and `logs/` are listed in `.gitignore`.

## Requirements
- Python 3.14 with `numpy 2.4.6`, `pandas 2.3.3`, `pyarrow 24.0.0`, `scipy 1.17.1` (`requirements.txt`)
- R 4.5.2 with `comorbidity 1.1.0`, `arrow 22.0.0.1`, `glmnet 4.1.10`, `e1071 1.7.17`,
  `survival 3.8.3`, `timeROC 0.4.1`, `rms 8.1.1`, `rmda 1.6`

## Running
```bash
export MIMIC_IV_DIR=/path/to/mimic-iv-3.1        # folder containing hosp/ and icu/
export EICU_CRD_DIR=/path/to/eicu-crd-2.0        # folder containing patient.csv.gz
export N_CORES=8                                 # optional, workers for stability selection
bash run_all.sh
```
R scripts must be run from the repository root (`run_all.sh` does this). A full run takes about
40 minutes on a 12-core machine; most of the time goes to reading `labevents` and to stability
selection. Seeds are fixed (split: NumPy `default_rng(42)`; R: `set.seed(42)` and the resample
index), and stability selection gives the same result for any number of cores.

## Pipeline
| Step | Script | Purpose |
|---|---|---|
| 1 | `python/01_cohort_outcomes.py` | Diabetic foot cohort (ICD-9/10 ulcer or gangrene); mortality and amputation outcomes |
| 2 | `python/02_diagnoses.py` | Sepsis, previous amputation, PAD, dialysis/ESKD (osteomyelitis for Table 1); export of diagnosis codes |
| 3 | `python/03_labs.py` | First creatinine, haemoglobin, glucose within 48 h; NLR, PLR, MLR |
| 4 | `python/04_medications.py` | Medication classes ordered within 48 h |
| 5 | `python/05_eicu.py` | eICU-CRD external cohort (diabetic foot infection ICU stays) |
| 6 | `R/06_cci_quan.R` | Charlson Comorbidity Index (Quan ICD-9-CM/ICD-10; MIMIC-IV and eICU-CRD) |
| 7 | `python/07_foot_admission.py` | Study population: foot-related principal diagnosis |
| 8 | `python/08_assemble.py` | Patient-level 70/30 split, 48-h landmark, log(x + 1) rule, candidate list |
| 9 | `R/09_stability_selection.R` | Bootstrap stability selection (LASSO ∩ SVM-RFE, 200 resamples) |
| 10 | `R/10_final_model.R` | Final Cox model, PH checks, cluster-robust variance, test-set evaluation, bootstrap validation, decision curve |
| 11 | `R/11_secondary_analyses.R` | Added value of blood-count ratios; threshold sensitivity; subgroup C-index |
| 12 | `R/12_threshold60_model.R` | Sensitivity model from the 60% stability threshold |
| 13 | `R/13_amputation.R` | Exploratory same-admission amputation model; competing-risk check |
| 14 | `R/14_external_eicu.R` | External evaluation in eICU-CRD |
| 15 | `python/15_descriptive_tables.py` | Table 1, Supplementary Tables S2 and S8, participant-flow counts |
| 16 | `R/16_figures_tables.R` | Table 2 hazard ratios in clinical units; model formula; Figures 1, 2, 3, S1, S2 |

`R/00_functions.R` holds the shared selection and cross-validation functions.

## Outputs and the manuscript
| Output (`results/`) | Manuscript |
|---|---|
| `tables/table1_split.csv` | Table 1 |
| `tables/flow_counts.csv` | Figure 1 |
| `tables/candidate_summary_final.csv` | Supplementary Table S2 |
| `tables/external_vs_development.csv` | Supplementary Table S8 |
| `tables/stability_mortality.csv` | Supplementary Table S3 |
| `tables/hr_clinical_units.csv` | Table 2 |
| `tables/final_model_coefficients.csv`, `model_formula.csv`, `final_model_baseline_survival.csv` | Supplementary Methods S3 |
| `tables/final_model_ph.csv`, `final_model_ph_timesplit.csv`, `final_model_cluster_robust.csv` | Supplementary Table S4 |
| `tables/final_model_test_performance.csv`, `final_model_km_groups.csv`, `final_model_dca.csv` | Table 3; Figure 3; Figure S1 |
| `tables/final_model_bootstrap_validation.csv`, `final_model_calibration_train.csv` | Supplementary Table S5 |
| `tables/sens_subgroups.csv`, `sens_ratio_added_value.csv`, `sens_threshold.csv` | Supplementary Tables S6, S7; Results |
| `tables/sens_model60_*.csv` | Supplementary Table S10 |
| `tables/external_eicu.csv` | Table 3 |
| `tables/stability_amputation.csv`, `amputation_*.csv` | Supplementary Table S9 |
| `figures/Figure_1`, `Figure_2`, `Figure_3`, `Figure_S1`, `Figure_S2` | Figures 1-3, S1-S2 |

Supplementary Table S1 (code lists) is documented in the docstrings of `python/01_cohort_outcomes.py`,
`02_diagnoses.py`, and `07_foot_admission.py`.

## Notes
- Diagnosis-based predictors use discharge ICD codes and are not strictly known at 48 hours; see the
  Limitations section of the article.
- In eICU-CRD, non-insulin glucose-lowering agents and calcium-channel blockers are almost never
  recorded in the first 48 hours of the ICU stay, so the external AUC mainly reflects the other eight
  predictors (see `sens_model60_performance.csv` for the model without them).
- The model is prognostic. Its hazard ratios, including those for medication classes, are not
  causal effects.

## Citation and licence
Please cite the article when it is published. <!-- add the reference and DOI here -->
The code is released under the MIT License (see `LICENSE`). The licence covers the code only; the
MIMIC-IV and eICU-CRD data remain under the PhysioNet Credentialed Health Data License.
