# Predicting Cesarean Delivery in Six Asian LMICs Using Machine Learning

## Predicting Cesarean Delivery in Six Asian LMICs Using Machine Learning: Determinants and Cross-National Insights

<div align="center">

[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge&labelColor=0d1117&logo=opensourceinitiative&logoColor=10b981)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active%20Research-7c3aed?style=for-the-badge&labelColor=0d1117)](https://github.com)
[![Journal](https://img.shields.io/badge/Output-Q1%20Journal%20Ready-00d4ff?style=for-the-badge&labelColor=0d1117)](https://github.com)
[![N](https://img.shields.io/badge/Sample-37%2C982%20Women-ff6b6b?style=for-the-badge&labelColor=0d1117)](https://github.com)
[![Countries](https://img.shields.io/badge/Countries-6%20Asian%20LMICs-f59e0b?style=for-the-badge&labelColor=0d1117)](https://github.com)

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
![DHS](https://img.shields.io/badge/DHS_Program-USAID%20Funded-00d4ff?style=flat-square&logoColor=white)

</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════════════╗
║  🏥  37,982 Women  ·  6 Countries  ·  17 ML Algorithms  ·  USAID   ║
║  🌏  Bangladesh · Nepal · Indonesia · Myanmar · Maldives · Pakistan  ║
║  🤖  Best Model: Extra Trees  →  Accuracy 0.88  ·  F1 Score 0.87   ║
╚══════════════════════════════════════════════════════════════════════╝
```

</div>

---

## Overview

This study develops and validates **machine learning models** to predict cesarean delivery among women aged 15–49 years across **six South and Southeast Asian low- and middle-income countries (LMICs)** using nationally representative **Demographic and Health Survey (DHS)** data funded by USAID. The analysis benchmarks 17 machine learning algorithms and applies global/local SHAP-based feature importance to identify the strongest sociodemographic, reproductive, and healthcare determinants of cesarean delivery across diverse national healthcare contexts.

**Analysis Pipeline:**

```
DHS Survey Data  (6 Countries · USAID-Funded · Cross-Sectional)
          │
          │  Bangladesh (2022) · Nepal (2022) · Indonesia (2023–24)
          │  Myanmar (2015–16) · Maldives (2016–17) · Pakistan (2017–18)
          ▼
   Preprocessing       cleaning · recoding · pooling · feature engineering
   (n = 37,982)        women 15–49 yrs · ≥1 live birth · complete delivery data
          │
          ▼
   Model Training      17 ML algorithms · stratified cross-validation
   (Python/sklearn)    Extra Trees · RF · GBM · XGBoost · LightGBM · CatBoost
                       + linear · naive bayes · KNN · SVM · baselines
          │
          ▼
   Model Evaluation    accuracy · F1 score · ROC-AUC · confusion matrix
          │
          ▼
   Explainability      global SHAP · local SHAP · cross-national feature ranking
   (SHAP)
          │
          ▼
   Outputs             300 DPI figures · CSV tables · policy brief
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

**Co-Author**

**Md Salek Miah**
Research Assistant, Department of Statistics
Shahjalal University of Science and Technology (SUST), Sylhet-3114, Bangladesh
📧 [saleksta@gmail.com](mailto:saleksta@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--5973--461X-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0005-5973-461X)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md_Salek_Miah-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/md-salek-miah-b34309329/)

**Affiliation**

Biostatistics, Epidemiology, and Public Health Research Team
Department of Statistics, Shahjalal University of Science & Technology (SUST), Sylhet-3114, Bangladesh

---

## Study Design & Data Source

### Survey Overview

This study used secondary data from the most recent **Demographic and Health Surveys (DHS)** conducted in six South and Southeast Asian countries. The DHS are **cross-sectional, nationally representative surveys** funded by the **United States Agency for International Development (USAID)** and conducted with the participation of national statistical and health agencies. Using structured questionnaires administered by trained interviewers, DHS surveys gather standardized data on reproductive health, maternal and child health, household sociodemographic characteristics, and healthcare service utilization. The **multi-country design** enables comparative analysis across diverse healthcare environments and provides cross-national evidence on the determinants of cesarean delivery in low- and middle-income settings.

### DHS Surveys Used

| 🌍 Country | 📅 Survey Year | 🔗 Source | 👩 Sample (n) |
|:-----------|:--------------|:----------|-------------:|
| 🇧🇩 **Bangladesh** | **2022** | [DHS Program](https://dhsprogram.com) | **5,043** |
| 🇳🇵 **Nepal** | **2022** | [DHS Program](https://dhsprogram.com) | **2,854** |
| 🇮🇩 **Indonesia** | **2023–24** | [DHS Program](https://dhsprogram.com) | **15,314** |
| 🇲🇲 **Myanmar** | **2015–16** | [DHS Program](https://dhsprogram.com) | **3,848** |
| 🇲🇻 **Maldives** | **2016–17** | [DHS Program](https://dhsprogram.com) | **2,643** |
| 🇵🇰 **Pakistan** | **2017–18** | [DHS Program](https://dhsprogram.com) | **8,280** |
| 🌏 **Pooled Total** | — | 6 LMICs | **37,982** |

> **Note:** Raw DHS microdata requires free registration at [dhsprogram.com](https://dhsprogram.com). Derived/aggregated CSV outputs in this repository are freely available without registration.

### Study Population & Eligibility

```
Target Population
      │
      ├─ Women of reproductive age: 15–49 years
      ├─ Had ≥ 1 live birth in the 5 years preceding the survey
      └─ Inclusion criterion: complete data on mode of delivery

                         ↓  After data cleaning & reconciliation

              ┌─────────────────────────────────────────┐
              │   Final Pooled Sample: n = 37,982       │
              ├──────────────────┬──────────────────────┤
              │  🇧🇩 Bangladesh  │   n =  5,043         │
              │  🇮🇩 Indonesia   │   n = 15,314         │
              │  🇲🇻 Maldives    │   n =  2,643         │
              │  🇲🇲 Myanmar     │   n =  3,848         │
              │  🇳🇵 Nepal       │   n =  2,854         │
              │  🇵🇰 Pakistan    │   n =  8,280         │
              └──────────────────┴──────────────────────┘
```

---

## Repository Structure

```
CS-Delivery-ML-LMICs/
│
├── README.md
├── data/
│   ├── merged_dhs_six_countries.csv      ← Pooled & preprocessed DHS dataset (n=37,982)
│   └── country_prevalence_summary.csv    ← Country-level C-section prevalence estimates
│
├── notebooks/
│   ├── 01_preprocessing.ipynb            ← Data cleaning · recoding · pooling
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
│   └── tables/                           ← Model performance & feature importance tables
│
└── LICENSE                               ← MIT License
```

---

## Quick Start

**Requirements:** Python `>= 3.9`

**Step 1 — Install Dependencies**

```bash
pip install -r requirements.txt
```

Or install manually:

```python
packages = [
    "pandas",           # data manipulation
    "numpy",            # numerical computing
    "scikit-learn",     # ML algorithms & evaluation
    "xgboost",          # XGBoost classifier
    "lightgbm",         # LightGBM classifier
    "catboost",         # CatBoost classifier
    "shap",             # model explainability (SHAP)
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
| **Study Design** | Cross-sectional · multi-country · secondary DHS data |
| **Funding Body** | USAID (via DHS Program) |
| **Outcome Variable** | Cesarean delivery (binary: Yes / No) |
| **Population** | Women aged 15–49 with ≥ 1 live birth in the preceding 5 years |
| **Eligibility** | Complete information on mode of delivery |
| **Countries** | Bangladesh · Nepal · Indonesia · Myanmar · Maldives · Pakistan |
| **Sample Size** | **37,982** women (pooled) |
| **Algorithms Tested** | 17 ML algorithms (tree-based, linear, bagging, boosting) |
| **Best Model** | **Extra Trees Classifier** |
| **Best Accuracy** | **0.88** |
| **Best F1 Score** | **0.87** |
| **Explainability** | Global SHAP + Local SHAP |
| **Output Format** | 300 DPI publication-ready figures |

---

## Model Performance Summary

| Model | Accuracy | F1 Score | AUC-ROC |
|:------|:--------:|:--------:|:-------:|
| ⭐ **Extra Trees** | **0.88** | **0.87** | — |
| Random Forest | — | — | — |
| Gradient Boosting | — | — | — |
| XGBoost | — | — | — |
| LightGBM | — | — | — |
| CatBoost | — | — | — |
| Logistic Regression | — | — | — |

> Full performance table available in `outputs/tables/model_comparison.csv`

---

## C-Section Prevalence by Country

| Country | Survey | n | C-Section Prevalence |
|:--------|:------:|--:|:--------------------:|
| 🇧🇩 Bangladesh | 2022 | 5,043 | **44.7%** ↑ Highest |
| 🇲🇻 Maldives | 2016–17 | 2,643 | — |
| 🇳🇵 Nepal | 2022 | 2,854 | — |
| 🇵🇰 Pakistan | 2017–18 | 8,280 | — |
| 🇲🇲 Myanmar | 2015–16 | 3,848 | — |
| 🇮🇩 Indonesia | 2023–24 | 15,314 | **17.6%** ↓ Lowest |
| 🌏 **Overall** | — | **37,982** | **24.6%** (95% CI: 23.8–25.4) |

---

## Key Predictors (SHAP Feature Importance)

Top determinants identified across all models and countries:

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
| **Maternal Health** | Predictive risk stratification for cesarean delivery |
| **Cross-National Analysis** | Comparative insights across six South & Southeast Asian LMICs |
| **Machine Learning** | Benchmarks 17 algorithms for maternal health prediction |
| **Explainability** | Global and local SHAP feature importance |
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
[![DHS Program](https://img.shields.io/badge/Data-DHS%20Program%20%7C%20USAID-00d4ff?style=flat-square)](https://dhsprogram.com)
[![SUST](https://img.shields.io/badge/University-SUST%20Bangladesh-f59e0b?style=flat-square)](https://www.sust.edu)

*⭐ Star this repo if it helped your research!*

</div>
