# ⛽ Fuel Price Prediction using Random Forest Regression

Predicting petrol prices using Machine Learning based on historical **Crude Oil Prices** and **USD-INR Exchange Rates**.

---

## 🚀 Project Overview

Fuel prices are influenced by various economic factors. In this project, a **Random Forest Regression** model is developed to estimate petrol prices using historical economic indicators.

The project demonstrates a complete Machine Learning workflow, including:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Model Training
- Model Evaluation
- Prediction
- Visualization

---

# 📸 Project Preview

## 📈 Actual vs Predicted Petrol Prices

![Actual vs Predicted](images/actual_vs_predicted.png)

---

## 🔥 Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

---

## 📊 Feature Importance

![Feature Importance](images/feature_importance.png)

---

## 📉 Residual Plot

![Residual Plot](images/residual_plot.png)

---

## 🎯 Model Performance

![Model Performance](images/model_performance.png)

---

# 🎯 Problem Statement

Petrol prices fluctuate due to multiple economic factors.

This project aims to estimate petrol prices using:

- Crude Oil Price (USD)
- USD-INR Exchange Rate

using a Random Forest Regression model.

---

# 📂 Dataset

**Dataset Used**

```
india_fuel_history_1947_2026.csv
```

### Input Features

- Crude Oil Price (USD)
- USD-INR Exchange Rate

### Target Variable

- Petrol Price (INR)

---

# 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- Joblib
- Jupyter Notebook

---

# 🤖 Machine Learning Model

Random Forest Regression

Random Forest combines multiple Decision Trees to improve prediction accuracy and reduce overfitting.

---

# ⚙️ Workflow

```
Load Dataset
      ↓
Data Cleaning
      ↓
Exploratory Data Analysis
      ↓
Feature Selection
      ↓
Train-Test Split
      ↓
Feature Scaling
      ↓
Random Forest Training
      ↓
Prediction
      ↓
Model Evaluation
      ↓
Feature Importance Analysis
```

---

# 📊 Model Performance

| Metric   | Score      |
| -------- | ---------- |
| R² Score | **0.9985** |
| MAE      | **₹0.54**  |
| RMSE     | **₹1.17**  |

---

# 📁 Project Structure

```
Fuel-Price-Prediction/

│── FuelPricePrediction_Random_Forest.ipynb
│── india_fuel_history_1947_2026.csv
│── fuel_price_model.pkl
│── requirements.txt
│── README.md
│── .gitignore

└── images
      │── actual_vs_predicted.png
      │── correlation_heatmap.png
      │── feature_importance.png
      │── residual_plot.png
      └── model_performance.png
```

---

# ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/harshitdxt/Fuel-Price-Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook FuelPricePrediction_Random_Forest.ipynb
```

---

# 📌 Limitations

This model uses only:

- Crude Oil Price
- USD-INR Exchange Rate

Actual petrol prices are also affected by:

- Government Taxes
- State VAT
- Dealer Commission
- Transportation Cost
- Marketing Margins
- Government Policies

Therefore, this model is intended as an educational machine learning project and should not be considered a production-ready forecasting system.

---

# 🔮 Future Improvements

- Include additional economic indicators
- Compare multiple ML algorithms
- Hyperparameter Optimization
- Live Fuel Price Prediction
- Flask/FastAPI Deployment
- Interactive Dashboard

---

# Author

**Harshit Dixit**

⭐ If you found this project useful, consider giving it a Star!
