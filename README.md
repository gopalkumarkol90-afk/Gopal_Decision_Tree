# Product Demand Level Classification

A Decision Tree classifier that predicts whether a product will have Low, Medium or High demand from its price, ad budget, rating, discount and season.

## Table of Contents
1. Project Overview
2. Dataset
3. Data Quality Issues and Cleaning
4. Methodology
5. Results
6. Tech Stack
7. How to Run
8. Repository Structure
9. Author

## 1. Project Overview

| Item | Detail |
|---|---|
| Problem type | Multi-class classification |
| Algorithm | Decision Tree (scikit-learn) |
| Target variable | demand_level (Low / Medium / High) |
| Business goal | Identify which factors drive product demand |
| Platform | Google Colab |

## 2. Dataset

File: gopal_decision_tree.xlsx (2,000 rows, 7 columns)

| Column | Type | Description |
|---|---|---|
| product_id | ID | Unique product code (PR0001 to PR2000) |
| price_inr | Numeric | Product price in INR |
| ad_budget_k | Numeric | Advertising budget (thousand INR) |
| customer_rating | Numeric | Average customer rating (1 to 5) |
| season | Categorical | Festive / Summer / Monsoon / Winter |
| discount_pct | Numeric | Discount offered (%) |
| demand_level | Target | Low / Medium / High |

Class distribution (raw): Medium 1,279, High 514, Low 207 (imbalanced).

## 3. Data Quality Issues and Cleaning

| # | Issue found | Fix applied |
|---|---|---|
| 1 | 30 duplicate rows | Removed (1,970 rows remain) |
| 2 | Missing values in ad_budget_k (83), season (93), discount_pct (62) | Median for numeric columns, mode for season |
| 3 | Inconsistent season text (FESTIVE, monsoon, " Winter") | Trimmed spaces and standardised case |
| 4 | Impossible values (discount above 100%, ad budget above 50) | Treated as missing, then imputed |

## 4. Methodology

1. Load and inspect the data
2. Clean the data (see section 3)
3. Explore class balance, season vs demand and correlations
4. One-hot encode season
5. Stratified 80/20 train-test split
6. Train a baseline unrestricted Decision Tree
7. Tune with GridSearchCV (5-fold, macro-F1, class_weight='balanced')
8. Evaluate with accuracy, precision, recall, F1 and a confusion matrix
9. Interpret with feature importance and a tree diagram
10. Predict demand for a new product

## 5. Results

| Metric | Score |
|---|---|
| Test accuracy | ~97% |
| Macro F1 | ~0.96 |
| Weighted F1 | ~0.98 |

Top drivers of demand:

| Rank | Feature | Importance |
|---|---|---|
| 1 | discount_pct | 0.43 |
| 2 | season_Festive | 0.19 |
| 3 | ad_budget_k | 0.19 |
| 4 | customer_rating | 0.18 |

Key insight: discount level is the strongest predictor of demand, and the Festive season adds a clear boost. Price has very little influence.

## 6. Tech Stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Google Colab

## 7. How to Run

1. Open Gopal_Decision_Tree_Colab.ipynb in Google Colab
2. Click Runtime, then Run all
3. Upload gopal_decision_tree.xlsx when prompted

## 8. Repository Structure

```
Gopal_Decision_Tree_Colab.ipynb   Full notebook
gopal_decision_tree.xlsx          Dataset
README.md                         Project documentation
```

## 9. Author

Gopal Kumar
MBA (Marketing & Business Analytics), Bhawanipur Global Campus
Roll No: 25277040093
Kolkata, West Bengal
