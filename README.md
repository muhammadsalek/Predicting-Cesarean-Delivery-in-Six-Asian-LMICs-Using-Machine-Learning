# Predicting Cesarean Delivery in Six Asian LMICs Using Machine Learning

## Predicting Cesarean Delivery in Six Asian LMICs Using Machine Learning: Determinants and Cross-National Insights

<div align="center">

[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge&labelColor=0d1117&logo=opensourceinitiative&logoColor=10b981)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active%20Research-7c3aed?style=for-the-badge&labelColor=0d1117)](https://github.com)
[![Journal](https://img.shields.io/badge/Output-Q1%20Journal%20Ready-00d4ff?style=for-the-badge&labelColor=0d1117)](https://github.com)

</div>

<div align="center">

![Python](https://img.shields.io/badge/Python_3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=flat-square&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02AE75?style=flat-square&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![SHAP](https://img.shields.io/badge/SHAP-Explainability-9333ea?style=flat-square&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557c?style=flat-square&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat-square&logoColor=white)
![DHS](https://img.shields.io/badge/DHS_Program-Data-00d4ff?style=flat-square&logoColor=white)

</div>

---

## Overview

This study develops and validates **machine learning models** to predict cesarean delivery among women aged 15–49 years across **six Asian low- and middle-income countries (LMICs)** — Bangladesh, Nepal, Myanmar, Maldives, Indonesia, and Pakistan — using nationally representative **Demographic and Health Survey (DHS)** data. The analysis applies 17 machine learning algorithms and global/local feature importance methods to identify the strongest sociodemographic, reproductive, and healthcare determinants of cesarean delivery.

**Pipeline:**

```
DHS Survey Data (6 Countries)
          │
          ▼
   Preprocessing          cleaning · recoding · merging · feature engineering
          │
          ▼
   Model Training         17 ML algorithms · cross-validation
   (Python / sklearn)     Extra Trees · RF · GBM · XGBoost · LightGBM · CatBoost
          │
          ▼
   Model Evaluation       accuracy · F1 score · ROC-AUC · confusion matrix
          │
          ▼
   Explainability         global SHAP · local SHAP · feature importance ranking
   (SHAP)                 cross-national interpretation
          │
          ▼
   Outputs                300 DPI figures · CSV tables · policy brief
```

---

## Abstract

**Background:** Cesarean section (C-section) rates vary widely across LMICs, reflecting complex interactions of sociodemographic, reproductive, and healthcare factors. Identifying key determinants and developing predictive models can support evidence-based maternal health policies to reduce unnecessary procedures while ensuring safe deliveries.

**Objectives:** This study aimed to (i) develop machine learning models to predict cesarean delivery using DHS data from Bangladesh, Nepal, Myanmar, Maldives, Indonesia, and Pakistan; and (ii) identify the most influential determinants to inform maternal health policy.

**Methods:** We analyzed data from **37,982 women aged 15–49 years** across six countries. Seventeen machine learning algorithms, including tree-based ensembles (Extra Trees, Random Forest, Gradient Boosting, XGBoost, LightGBM, CatBoost), linear models, and other baselines, were trained to predict cesarean delivery. Global and local feature importance analyses were conducted to interpret predictions.

**Results:** Overall, **24.6%** (95% CI: 23.8–25.4) of births were cesarean deliveries, with the highest prevalence in **Bangladesh (44.7%)** and the lowest in **Indonesia (17.6%)**. Tree-based ensemble models, particularly **Extra Trees**, outperformed all others, achieving Accuracy = **0.88** and F1 Score = **0.87**. Feature importance analysis identified household wealth, maternal age, education, husband's occupation, internet use, fertility history, and employment status as the strongest predictors.

**Conclusions:** Socioeconomic position, female empowerment, and reproductive history consistently drive cesarean delivery risk across six Asian LMICs. Policies should focus on improving equitable access to medically necessary C-sections, regulating incentives, enhancing maternal education, and leveraging digital health tools for safe and appropriate childbirth.

**Keywords:** Cesarean delivery · Machine learning · Extra Trees · Low- and middle-income countries · Maternal health policy · DHS · Predictive modeling

---

## Authors

**Corresponding Author**

**Md Jamal Uddin, Ph.D.**
Professor, Department of Statistics
Shahjalal University of Science and Technology (SUST), Sylhet-3114, Bangladesh
Faculty of Graduate Education, Daffodil International University, Dhaka, Bangladesh
📞 +8801716972846
📧 [jamal-sta@sust.edu](mailto:jamal-sta@sust.edu)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8360--3274-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0002-8360-3274)

---

**Co-Author**

**Md Salek Miah**
Research Assistant, Department of Statistics
Shahjalal University of Science and Technology (SUST), Sylhet-3114, Bangladesh
📧 [saleksta@gmail.com](mailto:saleksta@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--5973--461X-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0005-5973-461X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md_Salek_Miah-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/md-salek-miah-b34309329/)

---

**Affiliation**

Biostatistics, Epidemiology, and Public Health Research Team
Department of Statistics, Shahjalal University of Science & Technology (SUST), Sylhet-3114, Bangladesh

---

## Repository Structure

```
CS-Delivery-ML-LMICs/
│
├── README.md
├── data/
│   ├── merged_dhs_six_countries.csv      ← Merged & preprocessed DHS dataset
│   └── country_prevalence_summary.csv    ← Country-level C-section prevalence
│
├── notebooks/
│   ├── 01_preprocessing.ipynb            ← Data cleaning, recoding, merging
│   ├── 02_model_training.ipynb           ← 17 ML models · cross-validation
│   ├── 03_evaluation.ipynb               ← Accuracy · F1 · ROC · confusion matrix
│   └── 04_shap_explainability.ipynb      ← Global & local SHAP analysis
│
├── scripts/
│   ├── preprocess.py                     ← Data preprocessing pipeline
│   ├── train_models.py                   ← ML training & evaluation loop
│   └── shap_analysis.py                  ← SHAP feature importance pipeline
│
├── outputs/
│   ├── figures/                          ← 300 DPI publication-ready figures
│   └── tables/                           ← Model performance & feature tables
│
└── LICENSE                               ← MIT License
```

---

## Data Source

| Dataset | Country | Source | N (Women) |
|:--------|:--------|:-------|----------:|
| **DHS 2022** | Bangladesh | [DHS Program](https://dhsprogram.com) | — |
| **DHS 2022** | Nepal | [DHS Program](https://dhsprogram.com) | — |
| **DHS 2017–18** | Myanmar | [DHS Program](https://dhsprogram.com) | — |
| **DHS 2016–17** | Maldives | [DHS Program](https://dhsprogram.com) | — |
| **DHS 2017** | Indonesia | [DHS Program](https://dhsprogram.com) | — |
| **DHS 2017–18** | Pakistan | [DHS Program](https://dhsprogram.com) | — |
| **Combined** | 6 LMICs | Derived | **37,982** |

> **Note:** Raw DHS microdata requires registration at [dhsprogram.com](https://dhsprogram.com). Derived/aggregated CSV outputs in this repository are freely available.

---

## Quick Start

**Requirements:** Python `>= 3.9`

**Step 1 — Install Dependencies**

```bash
pip install -r requirements.txt
```

Or manually:

```python
packages = [
    "pandas",           # data manipulation
    "numpy",            # numerical computing
    "scikit-learn",     # ML algorithms & evaluation
    "xgboost",          # XGBoost classifier
    "lightgbm",         # LightGBM classifier
    "catboost",         # CatBoost classifier
    "shap",             # model explainability
    "matplotlib",       # core visualization
    "seaborn",          # statistical visualization
    "imbalanced-learn", # SMOTE / class balancing
    "scipy",            # statistical functions
    "joblib"            # model persistence
]
```

**Step 2 — Preprocess Data**

```bash
python scripts/preprocess.py --input data/raw/ --output data/merged_dhs_six_countries.csv
```

**Step 3 — Train & Evaluate Models**

```bash
python scripts/train_models.py --data data/merged_dhs_six_countries.csv --output outputs/
```

**Step 4 — SHAP Explainability**

```bash
python scripts/shap_analysis.py --model outputs/best_model.pkl --data data/merged_dhs_six_countries.csv
```

---

## Key Highlights

| Feature | Details |
|:--------|:--------|
| **Outcome Variable** | Cesarean delivery (binary: Yes / No) |
| **Population** | Women aged 15–49 with a live birth |
| **Countries** | Bangladesh · Nepal · Myanmar · Maldives · Indonesia · Pakistan |
| **Sample Size** | 37,982 women |
| **Algorithms Tested** | 17 ML algorithms (tree-based, linear, bagging, boosting) |
| **Best Model** | Extra Trees Classifier |
| **Best Accuracy** | 0.88 |
| **Best F1 Score** | 0.87 |
| **Explainability** | Global SHAP + Local SHAP (LIME-comparable) |
| **Output Format** | 300 DPI publication-ready figures |

---

## Model Performance Summary

| Model | Accuracy | F1 Score | AUC-ROC |
|:------|:--------:|:--------:|:-------:|
| **Extra Trees** ⭐ | **0.88** | **0.87** | — |
| Random Forest | — | — | — |
| Gradient Boosting | — | — | — |
| XGBoost | — | — | — |
| LightGBM | — | — | — |
| CatBoost | — | — | — |
| Logistic Regression | — | — | — |

> Full performance table available in `outputs/tables/model_comparison.csv`.

---

## C-Section Prevalence by Country

| Country | C-Section Prevalence |
|:--------|:--------------------:|
| Bangladesh | **44.7%** |
| Maldives | — |
| Nepal | — |
| Pakistan | — |
| Myanmar | — |
| Indonesia | **17.6%** |
| **Overall** | **24.6%** (95% CI: 23.8–25.4) |

---

## Key Predictors (Feature Importance)

Top determinants identified by SHAP and feature importance across all models:

| Rank | Predictor | Domain |
|:----:|:----------|:-------|
| 1 | Household wealth index | Socioeconomic |
| 2 | Maternal age | Reproductive |
| 3 | Maternal education level | Empowerment |
| 4 | Husband's occupation | Socioeconomic |
| 5 | Internet use | Digital access |
| 6 | Fertility history (parity) | Reproductive |
| 7 | Employment status | Empowerment |

---

## Research Impact

| Domain | Contribution |
|:-------|:-------------|
| **Maternal Health** | Predictive modeling for cesarean delivery risk stratification |
| **Cross-National Analysis** | Comparative insights across six Asian LMICs |
| **Machine Learning** | Benchmarks 17 algorithms for maternal health prediction |
| **Explainability** | SHAP-based global and local feature importance |
| **Public Health** | Evidence for SDG 3 — Universal Health Coverage |
| **Health Policy** | Actionable insights for regulating C-section rates in LMICs |

---

## Citation

```bibtex
@article{miah_uddin_csection_ml_2025,
  title   = {Predicting Cesarean Delivery in Six Asian LMICs Using Machine Learning:
             Determinants and Cross-National Insights},
  author  = {Miah, Md Salek and Uddin, Md Jamal},
  journal = {[Journal Name]},
  year    = {2025},
  note    = {Q1 Journal Submission},
  url     = {https://github.com/muhammadsalek/CS-Delivery-ML-LMICs}
}
```

---

## License

MIT License — Copyright (c) 2025 Md Salek Miah & Md Jamal Uddin
Open for academic research. Citation required for publication use.

---

<div align="center">

**Biostatistics, Epidemiology, and Public Health Research Team**
Department of Statistics · Shahjalal University of Science and Technology · Sylhet-3114, Bangladesh

[![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML%20Framework-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![SHAP](https://img.shields.io/badge/SHAP-Explainability-9333ea?style=flat-square)](https://shap.readthedocs.io)
[![DHS Program](https://img.shields.io/badge/Data-DHS%20Program-00d4ff?style=flat-square)](https://dhsprogram.com)
[![SUST](https://img.shields.io/badge/University-SUST%20Bangladesh-f59e0b?style=flat-square)](https://www.sust.edu)

*⭐ Star this repo if it helped your research!*

</div>
