# Predicting Student Performances with Multiple Linear Regression

An end-to-end machine learning portfolio project predicting the Performance Index of 10,000 students from hours studied, previous scores, sleep, practice papers, and extracurricular activities.

**Tools Used:** Python (pandas, NumPy, Matplotlib, seaborn, scikit-learn, statsmodels), Jupyter Notebook

**Methods / Metrics:** Exploratory Data Analysis (EDA), Correlation Analysis, Multiple Linear Regression, Regression Assumption Diagnostics, 5-Fold Cross-Validation, Model Comparison (Ridge, Lasso, Random Forest, Gradient Boosting), R², MAE, RMSE

---
## 📌 Case Overview

We want to know which study habits and background factors go with better academic results, so we can tell students and teachers what to decide and where to put efforts. We are going to build a simple, explainable model that predicts a student’s Performance Index and shows how much each factor contributes through Data Cleaning, EDA, and Modeling.

---

## 🗂️ Dataset

Access through:
https://www.kaggle.com/datasets/nikhil7280/student-performance-multiple-linear-regression?select=Student_Performance.csv

---

## 🖼️ Preview

<img width="728" height="296" alt="image" src="https://github.com/user-attachments/assets/e242f114-8884-40fc-b792-edef47004475" />

Comparing the model

---

### Key Insights

- Past performance is by far the strongest predictor. Previous Scores has a 0.92 correlation with the Performance Index, and each extra previous-score point goes with about +1.02 points.
- Study time is the second driver and the most controllable one. Each extra hour studied per day goes with about +2.85 points, holding the other features fixed. The average index rises roughly in a straight line from about 44 at 1 hour to about 66 at 9 hours.
- Sleep, practice papers and extracurricular activities have small effects. On a standardized scale (change per one standard deviation), their coefficients are only 0.04, 0.03 and 0.02, compared with 0.92 for Previous Scores and 0.39 for Hours Studied. Per unit they add +0.48, +0.19 and +0.61 points.
- A simple linear model is enough. In cross-validation, Linear Regression (R² 0.9887) matches Ridge and Lasso and is slightly ahead of Gradient Boosting (0.9878) and Random Forest (0.9850). The more complex models add nothing, so the easier-to-explain model is the right choice.

---

## 🗂️ Project Structure

```
Predicting-Student-Performances-with-Multiple-Linear-Regression/
├── Student_Performance_Prediction_with_Multiple_Linear_Regression.ipynb   # EDA + modeling + extra analysis
├── requirements.txt
├── Student_Performance.csv                       # download from Kaggle
└── README.md

```
---

## 👤 Author

**Darrel Christofer**
*(www.linkedin.com/in/darrel-christofer / christoferdarrel@gmail.com)*
