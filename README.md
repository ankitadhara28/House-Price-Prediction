# 🏡 House Price Prediction (Linear Regression)

A simple Machine Learning project that predicts house prices using the **California Housing Dataset** and a **Linear Regression** model.

---

## 📌 Overview
This project demonstrates a complete ML workflow:
- Load dataset  
- Explore data (EDA)  
- Preprocess & scale features  
- Split data into train/test sets  
- Train a Linear Regression model  
- Evaluate using MSE & R² Score  

---

## 📂 Dataset
Dataset used: `fetch_california_housing()` from scikit-learn.

**Features include:**
- Median income  
- House age  
- Avg rooms  
- Avg bedrooms  
- Population  
- Avg occupancy  
- Latitude & longitude  

**Target:**  
- `MedHouseValue` (median house price)

---

## 🔧 Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-Learn  

---

## 🚀 Steps Performed
1. Loaded dataset and converted to Pandas DataFrame  
2. Checked statistics (`df.describe()`) and missing values  
3. Plotted histogram of house prices  
4. Standardized features using `StandardScaler()`  
5. Split data (80% train, 20% test)  
6. Trained Linear Regression model  
7. Evaluated using MSE & R²  

---

## 📊 Results
Mean Squared Error (MSE): 0.5559
R² Score: 0.5758

## 📝 Conclusion
The Linear Regression model provides a decent baseline for predicting house prices.  
Accuracy can be improved using advanced models like Random Forest or Gradient Boosting.
