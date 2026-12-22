
# Clinical Risk Stratification and Phenotype Discovery

An end-to-end machine learning study investigating acute cardio-thrombotic complications and clinical admission phenotypes among gynecologic cancer patients using MIMIC-IV.

## Overview

This project combines supervised and unsupervised machine learning to investigate two complementary questions:

1. Can early clinical characteristics and laboratory measurements help stratify admissions associated with acute cardio-thrombotic complications?
2. Can clinically interpretable admission phenotypes be identified without using the outcome label?

The study emphasizes patient-level data separation, imbalanced classification, model calibration, interpretability, and statistical validation.

## Dataset

| Cohort Characteristic | Value |
|---|---:|
| Data source | MIMIC-IV v3.1 |
| Hospital admissions | 3,622 |
| Unique patients | 1,807 |
| Positive admissions | 329 |
| Positive outcome prevalence | 9.1% |

The cohort includes admissions associated with active gynecologic malignancies, using demographic information, prior clinical history, and first-24-hour laboratory measurements.

## Machine Learning Pipeline

```mermaid
flowchart TD
    A[MIMIC-IV Clinical Data] --> B[SQL Cohort Construction]
    B --> C[Outcome Definition]
    C --> D[Clinical Feature Engineering]
    D --> E[Supervised Learning]
    D --> F[Unsupervised Learning]
    E --> G[Patient-Grouped Validation]
    G --> H[Model Tuning and Calibration]
    H --> I[Held-Out Evaluation]
    F --> J[PCA]
    J --> K[Clustering]
    K --> L[Phenotype Profiling]
    L --> M[Statistical Validation]
    I --> N[Clinical Interpretation]
    M --> N
```

## Supervised Learning

Three classification models were evaluated:

- Logistic Regression
- XGBoost
- Support Vector Machine

The modeling pipeline incorporates:

- Patient-grouped development and test partitions
- Grouped cross-validation
- Numerical and categorical feature preprocessing
- Missing-value imputation
- Class imbalance handling
- Hyperparameter optimization
- Decision-threshold selection
- Probability calibration
- Permutation feature importance
- Sensitivity and error analysis

## Supervised Learning Results

Performance on the held-out patient-level test set:

| Model | AUROC | AUPRC | F1 | Balanced Accuracy |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.749 | 0.290 | 0.307 | 0.693 |
| Tuned XGBoost | 0.774 | 0.327 | 0.333 | 0.682 |
| Tuned SVM | 0.769 | 0.338 | 0.357 | 0.717 |

The tuned SVM achieved the strongest held-out AUPRC and balanced accuracy.

All three models exceeded the approximately 0.09 no-skill AUPRC baseline, demonstrating useful ranking performance despite substantial class imbalance.

## Unsupervised Phenotype Discovery

A separate analysis investigates clinically interpretable admission patterns without using the supervised outcome label during clustering.

Methods include:

- Principal Component Analysis (PCA)
- K-Means clustering
- Gaussian Mixture Models
- Internal clustering quality metrics
- Cluster stability assessment
- Clinical phenotype profiling
- Patient-clustered statistical analysis

Two admission phenotypes were identified:

| Phenotype | Admissions | Complication Rate |
|---|---:|---:|
| Higher-complexity / anemia-associated | 1,268 | 10.57% |
| Lower-history / less-anemic | 2,354 | 8.28% |

The higher-complexity phenotype showed greater prior clinical burden, anemia, and hospital utilization.

The observed outcome difference represents an exploratory association and does not establish causality or clinical utility.

## Key Findings

- Early structured clinical features provided useful but imperfect discrimination of admissions associated with complications.
- Patient-grouped validation reduced the risk of data leakage across repeated hospital admissions.
- Probability calibration was important because class weighting introduced risk overestimation.
- Coagulation-related features contributed to model performance but raised concerns about temporal precedence.
- Unsupervised learning identified clinically interpretable patterns associated with differences in clinical complexity.

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python, SQL |
| Data Engineering | Google BigQuery, MIMIC-IV |
| Data Processing | pandas, NumPy |
| Machine Learning | scikit-learn, XGBoost |
| Unsupervised Learning | PCA, K-Means, Gaussian Mixture Models |
| Statistical Analysis | SciPy, statsmodels |
| Visualization | Matplotlib, Seaborn |
| Experimentation | Jupyter Notebook, Google Colab |

## Limitations

- The study uses retrospective observational data from a single institution.
- Diagnosis-derived outcomes do not establish exact complication onset.
- First-24-hour measurements may overlap with early diagnostic or treatment processes.
- The positive outcome class is relatively small.
- Clinical missingness may reflect differences in care intensity.
- The phenotype solution depends on feature selection and preprocessing.
- External validation is required before any clinical application.

## Data Access and Reproducibility

This project uses the credentialed MIMIC-IV v3.1 dataset available through PhysioNet.

Access to the underlying dataset requires appropriate credentialing and acceptance of the applicable data use agreement.

Raw clinical records, patient-level derived datasets, and trained models are not distributed through this repository.

MIMIC-IV:
https://physionet.org/content/mimiciv/3.1/


## Getting Started

Clone the repository:

```bash
git clone https://github.com/ashka-pandya/clinical-risk-phenotyping.git
cd clinical-risk-phenotyping
pip install -r requirements.txt
```

Open `clinical_risk_phenotyping.ipynb` in Google Colab.

### Prerequisites

- Credentialed PhysioNet account
- Approved access to MIMIC-IV v3.1
- Authorized Google Cloud project
- BigQuery access to the MIMIC-IV datasets

### Execution Workflow

1. Authenticate with Google Cloud.
2. Configure your authorized Google Cloud project.
3. Execute the cohort construction and feature engineering queries.
4. Run patient-grouped model development and evaluation.
5. Perform calibration, sensitivity analysis, and phenotype discovery.

Notebook outputs have been cleared for public distribution.
Reported results reflect the original academic experiment.
BigQuery execution may incur Google Cloud charges.


## Disclaimer

This project is intended for academic and research purposes. It is not a clinically validated prediction or decision-support system.

---

Developed as part of the MS in Artificial Intelligence program at The University of Texas at Austin.
