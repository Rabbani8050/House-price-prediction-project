
# 🏠 House Price Prediction

A machine learning project that predicts house prices based on property features such as area, number of rooms, location, and amenities. Built as part of an Internship Week 1 Data Science project.

---

## 📌 Project Overview

Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property's fair value. This project builds regression models to predict house prices accurately and identifies which features most strongly influence price.

---

## 📂 Project Structure

```
HousePricePrediction/
│
├── analysis.ipynb              # Main Jupyter Notebook (all 5 tasks)
├── Housing.csv                 # Dataset used for training & testing
├── summary.pdf                 # 1-page written summary of findings
├── README.md                   # Project documentation (this file)
│
└── charts/
    ├── chart1_price_distribution.png     # Histogram of house prices
    ├── chart2_correlation_heatmap.png    # Feature correlation heatmap
    └── chart3_actual_vs_predicted.png   # Actual vs predicted prices
```

---

## 📊 Dataset

- **Source:** [Kaggle — Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
- **File:** `Housing.csv`
- **Size:** 545 rows × 13 columns
- **Target Column:** `price`

### Features

| Column | Type | Description |
|--------|------|-------------|
| `price` | Numeric | House price (target variable) |
| `area` | Numeric | Total area in square feet |
| `bedrooms` | Numeric | Number of bedrooms |
| `bathrooms` | Numeric | Number of bathrooms |
| `stories` | Numeric | Number of stories |
| `mainroad` | Categorical (yes/no) | Connected to main road |
| `guestroom` | Categorical (yes/no) | Has guest room |
| `basement` | Categorical (yes/no) | Has basement |
| `hotwaterheating` | Categorical (yes/no) | Has hot water heating |
| `airconditioning` | Categorical (yes/no) | Has air conditioning |
| `parking` | Numeric | Number of parking spaces |
| `prefarea` | Categorical (yes/no) | Located in preferred area |
| `furnishingstatus` | Categorical | furnished / semi-furnished / unfurnished |

---

## ✅ Tasks Completed

- **Task 1** — Data Loading & Exploration
- **Task 2** — Data Cleaning (null handling, duplicates, one-hot encoding)
- **Task 3** — Model Building (Linear Regression + Random Forest)
- **Task 4** — Visualizations (3 charts)
- **Task 5** — Insights & Summary

---

## 🤖 Models & Results

| Metric | Linear Regression | Random Forest |
|--------|:-----------------:|:-------------:|
| MAE | ₹2,52,861 | ₹3,42,104 |
| RMSE | ₹2,92,776 | ₹4,36,210 |
| R² Score | **0.9389** | 0.8643 |

> ✅ **Linear Regression outperformed Random Forest**, indicating that house pricing relationships in this dataset are largely linear.

---

## 📈 Visualizations

### Chart 1 — Price Distribution
Histogram showing how house prices are spread across the dataset.

### Chart 2 — Correlation Heatmap
Shows which features have the strongest relationship with house price.

### Chart 3 — Actual vs Predicted Prices
Scatter plot comparing the Random Forest model's predictions against real prices.

---

## 🔍 Key Insights

- **Top Features:** `area`, `bathrooms`, `bedrooms`, `stories`, `prefarea` were the most influential predictors of house price.
- **Model Accuracy:** Linear Regression achieved an R² of **93.89%**, meaning it explains ~94% of price variation.
- **Surprising Finding:** Linear Regression beat Random Forest — revealing that pricing in this dataset follows mostly linear patterns.
- **Business Recommendation:** Sellers should invest in adding bathrooms before listing — it yields the highest price premium per upgrade.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data loading & cleaning |
| NumPy | Numerical operations |
| Scikit-learn | ML models & evaluation |
| Matplotlib | Plotting charts |
| Seaborn | Correlation heatmap |
| ReportLab | PDF report generation |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/HousePricePrediction.git
cd HousePricePrediction
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn reportlab nbformat jupyter
```

### 3. Launch the notebook
```bash
jupyter notebook analysis.ipynb
```

---

## 📋 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
reportlab
nbformat
jupyter
```

> You can also install all at once:
> ```bash
> pip install pandas numpy matplotlib seaborn scikit-learn reportlab nbformat jupyter
> ```

---

## 👤 Author

**Your Name**  
Rabbani Holi


