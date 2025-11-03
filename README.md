# Workspace_project_ADean

---

# 🌍 Air Quality Analysis and Prediction – Workspace Project (A. Dean)

A Data Science project analyzing and predicting **Air Quality Index (AQI)** across major Indian cities using **machine learning models**.

---

## 📋 Objectives
- Clean and preprocess real-world air quality data (2015–2020)
- Explore relationships between pollutants and AQI
- Build predictive models (Linear Regression, Random Forest, Gradient Boosting)
- Evaluate model performance and identify key pollution drivers

---

## 🧾 Dataset
- **Source:** [Kaggle – Indian Air Quality Data (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
- **Provider:** Central Pollution Control Board (CPCB), India
- **Features:** PM2.5, PM10, NO₂, CO, SO₂, O₃, NH₃, AQI, and AQI Bucket  
- **Period:** 2015–2020  
- **Coverage:** 25+ major Indian cities  

---

## ⚙️ Tools & Libraries
| Category | Libraries |
|-----------|------------|
| **Data Processing** | pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Modeling** | scikit-learn |
| **Environment** | Jupyter Notebook, VS Code |

---

## 🧠 Methodology Overview
1. **Data Cleaning** – handled missing values, standardized city names, removed invalid readings  
2. **Exploratory Data Analysis (EDA)** – visualized AQI trends, pollutant correlations, and seasonal patterns  
3. **Modeling** – compared Linear Regression, Random Forest, and Gradient Boosting  
4. **Validation** – used MAE, RMSE, and R² for evaluation  
5. **Conclusion** – identified PM2.5, PM10, and CO as the strongest AQI predictors

---

## 📊 Model Performance Summary

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
|--------|--------|--------|------|
| Linear Regression | 27.67 | 41.18 | 0.82 |
| Random Forest | **18.31** | **31.02** | **0.90** |
| Gradient Boosting | 19.25 | 31.23 | 0.90 |

> ✅ **Final Model:** Random Forest – best balance between accuracy, interpretability, and generalization.

---

## 🔮 Future Enhancements
- Incorporate **meteorological data** (temperature, humidity, wind speed)  
- Add **time-series forecasting** (ARIMA, Prophet, LSTM)  
- Deploy an **interactive dashboard** using Streamlit or Power BI  
- Expand to **global AQI datasets** for comparative analysis  

---

## 📁 Repository Structure

├── city_day.csv # Dataset (source: CPCB / Kaggle)
├── QCTO---Workplace-Module-Notebook-AD.ipynb # Main analysis notebook
├── README.md # Project overview


---

## 👨‍💻 Author
**Alan Dean**  
📧 [alan.dean@ninetyone.com](mailto:alan.dean@ninetyone.com)  
🔗 [GitHub Profile](https://github.com/AlanJDean)

---

## 🏁 Acknowledgments
Special thanks to:
- [Kaggle](https://www.kaggle.com) for open data access  
- [CPCB India](https://cpcb.nic.in/) for national air quality data  
- Python open-source community for tools and resources enabling this analysis
