---
© 2026 Juan Carlos Hernandez | Computational Economist
---

# 🔬 Research Methodology

**Systematic approach to O*NET task-level AI exposure analysis**

## **Data Sources**
O*NET 27.3 task database (80 Management/Entrepreneurship occupations)

Pew Research AI exposure classifications (Low/Medium/High)

Work activity importance and level ratings

BrightOutlook occupation flags


## **Feature Engineering Process**

Task Extraction

3,040 work activities across 80 occupations

ImportanceRating × LevelRating → Skill_Intensity

## **AI Exposure Classification**


AIExposureLevel: Low/Medium/High → Numeric scoring

## **Risk Score Calculation**

AI_Risk_Score = ImportanceRating × AI_Exposure_Weight
Future_Proof_Score = 5 - Avg_AI_Risk_Per_Occupation

Vulnerability Labeling
AI_Vulnerability = "High" if AI_Risk_Score > Threshold
High_AI_Exposure_Pct = % tasks with High exposure

## **Aggregation & Clustering**

* Occupation-level summaries
* Management/Entrepreneurship cluster analysis


## **Data Pipeline**
Raw O*NET → Python Processing → ML-Ready Features → Production CSV

Input: 3,040 raw task records
Output: 12 ML features per task
Format: Production CSV (sklearn/XGBoost compatible)
Version: Reproducible v1.0 pipeline


## **Key Research Decisions**

Focused on Management/Entrepreneurship cluster (policy relevance)

Used Pew-validated AI exposure weights

Prioritized BrightOutlook occupations (future labor market)

Engineered both regression + classification targets


## **Validation Approach**
Cross-checked AI exposure against occupation benchmarks

Relative importance rankings for economic interpretability

Cluster analysis confirmed expected patterns

Production-ready format verified


## **Navigation**
[🏠 Home](/wiki/Home) | **🔬 Methodology** | [📊 Datasets](/wiki/Datasets) | [🧠 Skills](/wiki/Skills-Matrix) | [💼 Impact](/wiki/Research-Impact)

**Next: [Datasets](/wiki/Datasets)**





