# 🌲 Forest Cover Type Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Predicts which of 7 forest cover types grows on a 30×30 m patch of land from cartographic data (elevation, slope, soil type, distance to water and roads…), comparing four classifiers.

## 📊 Results

| Model | Cross-validated accuracy |
|---|---|
| **Random Forest** (200 trees, tuned) | **92.9%** |
| XGBoost (200 trees, depth 6, lr 0.1) | 80.6% |

Logistic regression and a decision tree are compared as baselines.

## ⚙️ How it works

1. EDA: class balance, feature distributions, correlations (54 features).
2. Preprocessing: features scaled with `StandardScaler`.
3. Models: Logistic Regression, Decision Tree, Random Forest, XGBoost.
4. `GridSearchCV` tuning for Random Forest and XGBoost, cross-validated accuracy, feature importance.

## 📁 Data

Download the [UCI Covertype dataset](https://archive.ics.uci.edu/dataset/31/covertype) and save it as
`data/covertype.csv`.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
jupyter notebook "Task-3.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Elevvo Machine Learning internship (Task 3) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
