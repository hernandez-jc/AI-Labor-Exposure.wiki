---
© 2026 Juan Carlos Hernandez | Computational Economist
---

# 📊 Datasets

**Production-ready sample dataset (25 rows from 3,040 total records)**

## **Live Sample Download**
[📁 Sample-AI-Labor-Exposure_Dataset.csv](https://github.com/hernandez-jc/AI-Labor-Exposure/blob/main/data/Sample-AI-Labor-Exposure_Dataset.csv)

## **Dataset Structure (Key ML Features)**

| Column | Description | ML Use Case |
|--------|-------------|-------------|
| **OnetCode** | Occupation identifier | Grouping/aggregation |
| **WorkActivityID** | Specific task identifier | Granular analysis |
| **WorkActivityTitle** | Task description | Interpretability |
| **ImportanceRating** | Economic significance (1-5) | Weighting factor |
| **LevelRating** | Skill complexity (1-5) | Skill intensity |
| **AIExposureLevel** | AI automation potential | Exposure classification |
| **AI_Risk_Score** | **Importance × Exposure** | **Regression target** |
| **AI_Vulnerability** | High/Low binary label | **Classification target** |
| **Future_Proof_Score** | **5 - Avg AI risk** | **Policy metric** |

## **Sample Data Preview**

OnetCode: 15-2099.01 | Getting Information | Importance: 4.2 | AI Risk: 12.6 | Vulnerability: HIGH
OnetCode: 15-2099.01 | Monitoring Processes | Importance: 3.9 | AI Risk: 7.8 | Vulnerability: HIGH
OnetCode: 15-2099.01 | Inspecting Equipment | Importance: 3.6 | AI Risk: 3.6 | Vulnerability: Low


## **Full Dataset Specifications (3,040 Records)**

✅ 80 Management/Entrepreneurship occupations

✅ 3,040 work activity records total

✅ 12 ML features per task record

✅ Production CSV format (sklearn/XGBoost ready)

✅ Reproducible v1.0 methodology

✅ BrightOutlook occupation flags included


## **Ready For:**
Occupation-level aggregation

Regression modeling (AI_Risk_Score)

Binary classification (AI_Vulnerability)

Clustering analysis (High_AI_Exposure_Pct)

Labor economics policy analysis


## **Technical Specifications**
Format: CSV (UTF-8)
Rows: 25 sample / 3,040 production
Features: 19 total (12 ML engineered)
Compatible: pandas, sklearn, XGBoost, TensorFlow
Generated: Python computational pipeline v1.0


## **Navigation**
[🏠 Home](/wiki/Home) | [🔬 Methodology](/wiki/Methodology) | **📊 Datasets** | [🧠 Skills](/wiki/Skills-Matrix) | [💼 Impact](/wiki/Research-Impact)

**Next: [Skills-Matrix](/wiki/Skills-Matrix)**



