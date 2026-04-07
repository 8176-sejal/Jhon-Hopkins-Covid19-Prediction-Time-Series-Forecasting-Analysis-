# 🦠 Jhon Hopkins Covid19 Prediction Time Series Forecasting & Analysis

## 📌 Project Overview
This project focuses on analyzing and forecasting global COVID-19 trends using real-world datasets from Johns Hopkins University. The goal is to understand how the pandemic evolved over time and build predictive models that can help in proactive healthcare planning.

The analysis covers three key metrics:
- Confirmed Cases  
- Death Cases  
- Recovered Cases  

Using time-series techniques and machine learning models, this project transforms raw data into meaningful insights and forecasts.

---

## 🎯 Objective
- Perform end-to-end exploratory data analysis (EDA) on global COVID-19 data  
- Convert raw time-series data into a structured format for modeling  
- Build and compare multiple models for forecasting  
- Evaluate model performance using appropriate metrics  
- Provide actionable insights for healthcare decision-making  

---

## 📂 Dataset
- Source: Johns Hopkins University (CSSE COVID-19 Data Repository)  
- Type: Time-series data (daily updates)  
- Coverage: Global (country-level aggregation)  

Each dataset contains:
- Date-wise cumulative counts  
- Geographic details (Country/Region, Province/State)  

---

## ⚙️ Approach

### 1. Data Preprocessing
- Removed irrelevant and inconsistent columns (e.g., Province/State with missing values)  
- Aggregated data at the country and global level  
- Converted cumulative values into daily cases  
- Handled missing values and ensured clean time indexing  

---

### 2. Feature Engineering
- Created lag features (1-day, 7-day, 14-day) to capture temporal dependencies   
- Ensured proper chronological train-test split to avoid data leakage  

---

### 3. Exploratory Data Analysis
- Analyzed global trends of confirmed, deaths, and recoveries  
- Observed exponential growth patterns and volatility  
- Identified non-stationary behavior in time-series data  

---

### 4. Model Building
The following models were implemented and compared:

- Linear Regression (Baseline)
- K-Nearest Neighbors (KNN)
- Random Forest Regressor
- XGBoost Regressor
- ARIMA (Time-Series Model)

---

## 📊 Model Performance (R² Score)

| Model | Confirmed (%) | Death (%) | Recovered (%) |
|------|--------------|----------|---------------|
| Linear Regression | 87.42 | 96.64 | 80.31 |
| KNN | 99.97 | 99.98 | 99.97 |
| Random Forest | 99.67 | 99.84 | 99.23 |
| XGBoost | 99.91 | 99.94 | 99.88 |
| ARIMA | 97.87 | 99.30 | 98.04 |

---

## 🔍 Key Insights
- COVID-19 data shows strong **time dependency and non-stationarity**  
- Tree-based and boosting models capture **non-linear patterns effectively**  
- XGBoost delivered the most **consistent performance across all targets**  
- ARIMA performed well for time-series forecasting with interpretable trends  
- High R² scores indicate strong fit, but careful validation is required due to data volatility  

---

## 🚧 Challenges Faced
- Handling wide-format time-series data with hundreds of date columns  
- Managing non-stationary and rapidly changing trends  
- Preventing overfitting in high-capacity models  
- Interpreting model performance in a real-world forecasting context  

---

## 💡 Learnings
- Feature engineering is critical for time-series ML models  
- Model selection should align with data behavior, not just performance metrics  
- Time-aware validation is essential to avoid misleading results  
- Combining ML and statistical models provides better insights  

---

## 🏥 Recommendations
- Use short-term forecasts to support healthcare resource planning  
- Monitor sudden spikes using daily trend analysis  
- Combine ML models with time-series approaches for better reliability  
- Integrate external factors (mobility, vaccination, policies) for improved accuracy  

---

## 🛠️ Tech Stack
- Python (Pandas, NumPy)  
- Visualization: Matplotlib, Seaborn  
- Machine Learning: Scikit-learn, XGBoost  
- Time-Series: Statsmodels (ARIMA)  

---

## 📁 Project Structure
├── data/      
├── notebooks/                                                      
│ └── covid_analysis.ipynb                            
├── README.md             

---

## 📌 Final Note
This project demonstrates how real-world time-series data can be transformed into actionable insights using a combination of data analysis, feature engineering, and predictive modeling. It reflects practical understanding of handling large datasets and building reliable forecasting pipelines.


---

## 👩‍💻 Author
**Sejal Kumari**  
Aspiring Data Analyst / Data Scientist  

---

## ⭐ If you found this project useful, feel free to give it a star!
