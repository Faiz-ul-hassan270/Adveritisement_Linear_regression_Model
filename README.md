# Adveritisement_Linear_regression_Model
# 📈 Linear Regression — Advertising Sales Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge"/>
</p>

---

## 🎯 Project Overview

> **Goal:** Predict product **sales** based on advertising spend across **TV**, **Radio**, and **Newspaper** channels using Linear Regression.

This project demonstrates a complete **end-to-end machine learning pipeline** — from raw data exploration to model deployment — using the classic **Advertising dataset**.

---

## 📂 Project Structure

```
📦 Linear Regression Project
 ├── 📓 Linear_Regression.ipynb     # Main Jupyter Notebook
 ├── 📊 Advertising.csv             # Dataset
 ├── 🤖 final_sales_model.joblib    # Saved Trained Model
 └── 📄 README.md                   # You are here!
```

---

## 📊 Dataset

| Feature       | Description                          |
|---------------|--------------------------------------|
| `TV`          | Ad spend on TV (in thousands $)      |
| `radio`       | Ad spend on Radio (in thousands $)   |
| `newspaper`   | Ad spend on Newspaper (in thousands $)|
| `sales`       | Product sales (target variable)      |

---

## 🔄 Workflow

```
📥 Load Data
    ↓
🔍 Exploratory Data Analysis (EDA)
    ↓
🛠️ Feature Engineering  (Total_spent = TV + Radio + Newspaper)
    ↓
✂️ Train-Test Split  (70% Train | 30% Test)
    ↓
🤖 Train Linear Regression Model
    ↓
📏 Model Evaluation  (MAE, MSE, RMSE)
    ↓
📉 Residual Analysis
    ↓
🧪 Probability Plot (Q-Q Plot)
    ↓
💾 Save & Deploy Model
```

---

## 🧪 Model Performance

### 📐 Evaluation Metrics
| Metric | Description |
|--------|-------------|
| **MAE** | Mean Absolute Error |
| **MSE** | Mean Squared Error |
| **RMSE** | Root Mean Squared Error |

### 📌 Feature Coefficients (Final Model)

| Feature      | Coefficient    | Impact |
|--------------|----------------|--------|
| `TV`         | +0.4576        | 📈 Strong Positive |
| `radio`      | +0.1885        | 📈 Moderate Positive |
| `newspaper`  | -0.0010        | 📉 Slightly Negative |

> 💡 **Insight:** TV advertising has the **strongest positive impact** on sales. Newspaper ads show minimal or slightly negative effect.

---

## 🔍 Key Findings

- ✅ **Positive correlation** found between total ad spend and sales
- ✅ **Residuals are randomly distributed** → Linear Regression is appropriate for this data
- ✅ **Q-Q Plot** confirms residuals are nearly **normally distributed**
- ✅ Model trained on full data and **saved using Joblib** for deployment

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `NumPy` | Numerical computations |
| `Pandas` | Data manipulation |
| `Matplotlib` | Data visualization |
| `Seaborn` | Statistical plots |
| `Scikit-Learn` | ML model & evaluation |
| `SciPy` | Probability stats (Q-Q Plot) |
| `Joblib` | Model saving & loading |

---

## 🚀 Getting Started

### 1️⃣ Clone / Download the Notebook

```bash
git clone https://github.com/your-username/linear-regression-ads.git
cd linear-regression-ads
```

### 2️⃣ Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy joblib
```

### 3️⃣ Run the Notebook

```bash
jupyter notebook Linear_Regression.ipynb
```

### 4️⃣ Load Saved Model

```python
from joblib import load

model = load('final_sales_model.joblib')
prediction = model.predict([[TV_spend, radio_spend, newspaper_spend]])
print(f"Predicted Sales: {prediction[0]:.2f}")
```

---

## 💡 Example Prediction

```python
# If you spend $200k total on advertising:
spend = 200
predicted_sales = 0.04868788 * spend + 4.24302822
# → Predicted Sales Growth ≈ 13%
```

---

## 📸 Visualizations Included

- 📍 **Scatter Plot** — Total Spend vs Sales
- 📍 **Regression Plot** — Best fit line with confidence interval
- 📍 **Multi-feature Plots** — TV, Radio, Newspaper vs Sales
- 📍 **Residual Plot** — Random dispersion check
- 📍 **Histogram** — Residuals distribution
- 📍 **Q-Q Plot** — Normality check

---

## 👨‍💻 Author

> Made with ❤️ using Python & Scikit-Learn  
> Feel free to ⭐ star this repo if you found it helpful!

---

<p align="center">
  <i>"The goal is to turn data into information, and information into insight."</i><br/>
  — Carly Fiorina
</p>
