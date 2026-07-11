# 🛒 Retail Demand Forecasting using Walmart Store Sales Data

## 📌 Project Overview

This project develops an end-to-end Machine Learning solution to forecast Walmart weekly sales using historical sales data and external business factors. The objective is to help retailers improve inventory planning, optimize promotions, and make better business decisions through accurate demand forecasting.

---

## 🎯 Business Objective

Predict **Weekly Sales** for Walmart stores and departments by analyzing:

- Historical sales
- Holiday information
- Temperature
- Fuel Price
- CPI
- Unemployment
- Store Type
- Store Size
- Markdown values

---

## 📂 Dataset

Dataset: **Walmart Store Sales Forecasting (Kaggle)**

Files Used:

- train.csv
- test.csv
- features.csv
- stores.csv

Target Variable:

**Weekly_Sales**

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- LIME
- Joblib
- Jupyter Notebook

---

## 🔄 Project Workflow

1. Data Loading
2. Data Cleaning
3. Data Integration
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Time Series Train-Test Split
7. Model Building
8. Hyperparameter Tuning
9. Model Evaluation
10. Residual Analysis
11. SHAP Explainability
12. LIME Explainability
13. Business Recommendations

---

## 📊 Exploratory Data Analysis

The following analyses were performed:

- Weekly Sales Distribution
- Sales Trend Analysis
- Holiday Impact
- Correlation Heatmap
- Store-wise Sales
- Department-wise Sales
- Temperature vs Sales
- Fuel Price vs Sales
- Monthly Sales Trend

---

## ⚙️ Feature Engineering

Created new features including:

- Year
- Month
- Week
- Quarter
- Lag_1
- Lag_2
- Rolling Mean
- Rolling Standard Deviation
- Sales Growth
- Total MarkDown
- Store Average Sales
- Department Average Sales

---

## 🤖 Machine Learning Models

The following models were trained and compared:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

---

## 📈 Model Evaluation Metrics

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)
- Weighted Mean Absolute Error (WMAE)
- R² Score

TimeSeriesSplit Cross Validation was used for robust model evaluation.

---

## 🔍 Model Explainability

### SHAP

SHAP was used to identify the most important features influencing sales predictions.

### LIME

LIME was used to explain individual predictions and improve model transparency.

---

## 💼 Business Recommendations

- Increase inventory before holidays.
- Optimize markdown campaigns.
- Forecast weekly demand to reduce stock-outs.
- Allocate products based on store-level demand.
- Continuously retrain the model using new sales data.

---

## 📁 Project Structure

```
HemanthKumar_RetailDemandForecasting/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   ├── features.csv
│   ├── stores.csv
│   └── cleaned_walmart_sales.csv
│
├── docs/
│   └── ProcessFlow.pdf
│
├── Retail_Demand_Forecasting.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/HemanthKumar_RetailDemandForecasting.git
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Retail_Demand_Forecasting.ipynb
```

---

## 📌 Results

After comparing multiple models:

| Model | Status |
|--------|--------|
| Linear Regression | Baseline Model |
| Random Forest | Improved Performance |
| XGBoost | Best Performing Model |

The XGBoost model achieved the best overall forecasting performance and was selected as the final model.

---

##  Future Improvements

- LSTM-based demand forecasting
- Facebook Prophet
- Real-time prediction dashboard
- Streamlit deployment
- Automated model retraining

---

## AUthor

**Hemanth Kumar**

AI / Machine Learning Enthusiast

---

##  License

This project was developed as part of an AI Engineer technical assessment and is intended for educational purposes.