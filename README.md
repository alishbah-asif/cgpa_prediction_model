# CGPA Prediction Model

A **Probability & Statistics** project that identifies key predictors of student GPA and builds predictive models using classical statistics and machine learning — on a dataset of **2,392 students**.

---

## 🔍 Overview

Two approaches are compared:

| Model | MSE | R² |
|---|---|---|
| **Multiple Linear Regression** | **0.0402**  | **95.14%** |
| Random Forest Regression | 0.0591 | 92.85% |

**MLR wins** — the relationship between the chosen variables and GPA is largely linear, making the simpler model more precise.

---

## Project Structure

```
├── project_code.ipynb       # Main Jupyter notebook (all 5 tasks)
├── cgpa_dataset.xlsx        # Dataset (2,392 students, 8 variables)
├── project_report.pdf       # Final written report
├── report_latex.tex         # LaTeX source of the report
├── boxplot.png              # Box & whisker plots for all variables
├── scatterplot.png          # Pair plot / scatter matrix
├── model_comparison.png     # Actual vs Predicted (MLR & RF)
├── mse_chart.png            # MSE comparison bar chart
├── random_forest.png        # Random Forest feature importance chart
└── README.md
```

---

## Dataset

- **Source:** [Kaggle – Student Performance Dataset](https://www.kaggle.com/)
- **Size:** 2,392 rows × 8 columns, zero missing values

| Variable | Type | Range | Description |
|---|---|---|---|
| GPA *(target)* | Continuous | 0.00–4.00 | Grade Point Average |
| ParentalEducation | Ordinal | 0–4 | Parent's education level |
| StudyTimeWeekly | Continuous | 0–19.98 hrs | Avg. weekly study hours |
| Absences | Discrete | 0–29 days | School days missed |
| Tutoring | Binary | 0/1 | Received tutoring |
| ParentalSupport | Ordinal | 0–4 | Level of parental support |
| Extracurricular | Binary | 0/1 | Extracurricular participation |
| Sports | Binary | 0/1 | Sports participation |

---

## Notebook Walkthrough

The notebook (`project_code.ipynb`) covers 5 tasks end-to-end:

**Task 1 — Data Loading & Inspection**
- Loaded via `pandas`, confirmed shape (2392 × 8), zero nulls, selected relevant columns

**Task 2 — Summary Statistics**
- Mean, median, mode, Q1, Q3, IQR, min, max for all variables

**Task 3 — Box & Whisker Plots**
- Color-coded plots for all 8 variables; IQR-based outlier detection

**Task 4 — Scatter Plot Grid**
- Full pair plot using `seaborn`; Pearson correlation of each variable with GPA
- Strongest correlation: **Absences → r = −0.919**

**Task 5 — Model Estimation & Comparison**
- 80/20 train-test split (random seed = 42)
- OLS regression with hypothesis testing (α = 0.05) via `statsmodels`
- Random Forest with feature importance via `scikit-learn`
- Side-by-side visual comparison of both models

---

## Key Results

**MLR Equation:**
```
GPA = 2.5453
    − 0.0997 × Absences
    + 0.2563 × Tutoring
    + 0.1890 × Extracurricular
    + 0.1833 × Sports
    + 0.1495 × ParentalSupport
    + 0.0293 × StudyTimeWeekly
    + 0.0016 × ParentalEducation  ← not significant (p = 0.74)
```

**Random Forest Feature Importance:**
| Variable | Importance |
|---|---|
| Absences | **85.7%** |
| StudyTimeWeekly | 6.7% |
| ParentalSupport | 3.4% |
| Tutoring | 1.5% |
| Others | < 1% each |

---

## Key Findings

-  **Absences** is the dominant predictor in both models (r = −0.919, RF importance = 85.7%)
-  **Tutoring** and **Study Time** both positively impact GPA
-  **Extracurricular** and **Sports** show meaningful positive associations
-  **Parental Support** significantly benefits academic performance
-  **Parental Education level** is statistically *non-significant* in both models

---

## Libraries Used

```python
pandas, numpy          # data loading & statistics
matplotlib, seaborn    # visualizations
statsmodels            # OLS regression & hypothesis testing
scikit-learn           # Random Forest, train/test split, metrics
```

---

## How to Run

1. Clone the repo and open the folder
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn statsmodels scikit-learn openpyxl
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook project_code.ipynb
   ```
4. Make sure `cgpa_dataset.xlsx` is in the same directory as the notebook
5. Run all cells top to bottom

---

## Report

The full written report (methodology, analysis, conclusions) is available as [`project_report.pdf`](./project_report.pdf). LaTeX source is in [`report_latex.tex`](./report_latex.tex).

---


