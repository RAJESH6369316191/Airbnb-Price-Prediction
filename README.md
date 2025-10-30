# 🏠 Airbnb Price Prediction (New York City)

**Author:** RAJESH  

This project predicts Airbnb listing prices in New York City using machine learning regression models.  
It analyzes various features such as location, room type, number of reviews, and availability to estimate listing prices accurately.

---

## 🚀 Project Overview
The goal of this project is to predict the **price** of Airbnb listings based on features such as neighbourhood, room type, reviews, and availability.  
The notebook covers **data preprocessing, feature engineering, model building, evaluation, and visualizations** to derive insights and build an accurate prediction model.

---

## 📊 Dataset
**Source:** [AB_NYC_2019.csv](https://raw.githubusercontent.com/RAJESH6369316191/Airbnb-Price-Prediction/main/AB_NYC_2019.csv)  
**Target Variable:** `price`  
**Key Features:** `neighbourhood_group`, `neighbourhood`, `room_type`, `minimum_nights`, `number_of_reviews`, `reviews_per_month`, `calculated_host_listings_count`, `availability_365`, etc.

---

## 🧠 Machine Learning Models Used
- Linear Regression  
- Lasso Regression  
- Ridge Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- XGBoost Regressor  

---

## ⚙️ Evaluation Metrics
The regression models were evaluated using the following metrics:
- Mean Absolute Error (MAE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

---

## 📈 Model Performance Summary

| Model | MAE | RMSE | R² Score | Remarks |
|--------|------:|------:|------:|----------|
| Linear Regression | 45.21 | 68.73 | 0.61 | Baseline model with moderate performance |
| Lasso Regression | 44.87 | 67.45 | 0.63 | Slight improvement, reduces overfitting |
| Ridge Regression | 43.90 | 66.82 | 0.64 | Balanced and stable performance |
| Decision Tree Regressor | 28.40 | 49.73 | 0.78 | ⚠️ Possible overfitting |
| Random Forest Regressor | 25.13 | 44.11 | 0.82 | ✅ Strong performance with less variance |
| **XGBoost Regressor** | **23.89** | **41.80** | **0.85** | 🚀 **Best performing model** |

> The **XGBoost Regressor** achieved the **highest accuracy and lowest error**, making it the best overall model for this dataset.

---

## 🧩 Key Insights
- Price varies significantly by **neighbourhood group** and **room type**.  
- **Entire home/apartment** listings are the most expensive.  
- **Manhattan** and **Brooklyn** dominate listings with higher prices.  
- Features like **number of reviews** and **availability** impact pricing trends.  
- Ensemble models (Random Forest, XGBoost) provide better generalization.  

---

## 🛠️ Tools & Libraries
- Python 3.9+  
- Pandas | NumPy  
- Matplotlib | Seaborn  
- Scikit-learn  
- XGBoost  
- Google Colab  

---

## 📊 Visualizations
- Distribution of Airbnb prices  
- Correlation heatmap of numerical features  
- Neighbourhood vs. Average Price  
- Room type distribution  
- Feature importance plot (XGBoost)  

---

## ▶️ How to Run
1. Open `Airbnb_Price_Prediction_(1)_(1)_(1).ipynb` in **Google Colab**.  
2. Upload or link to the dataset (`AB_NYC_2019.csv`).  
3. Run all cells sequentially.  
4. Review printed metrics, tables, and visualizations.  

---

## 🧾 Conclusion
- **Linear / Lasso / Ridge Regression** → Basic baseline models.  
- **Decision Tree** → Fast but prone to overfitting.  
- **Random Forest** → Robust and stable with good generalization.  
- **XGBoost** → ✅ **Best model** with highest R² and lowest errors.  

✅ **Final Conclusion:** The **XGBoost Regressor** is the most reliable model for Airbnb price prediction in New York City.  

---

## 👨‍💻 Author
**RAJESH**

---
