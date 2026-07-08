# 🚗 Car Price Prediction with Machine Learning

This project implements a machine learning model to predict the resale price (`Selling_Price`) of used cars based on various features such as the original showroom price, car age, and usage details. 📈

## 📊 Dataset
This project relies on a used-car dataset. Please download the dataset and place it in your project directory.
* **Dataset Link:** https://www.kaggle.com/datasets/vijayaadithyanvg/car-price-predictionused-cars

## 🛠️ Project Overview
The primary objective of this notebook is to analyse the factors that affect car depreciation and to build a predictive model. Key steps include:
- **Data Preprocessing:** Cleaning duplicate entries and calculating `Car_Age` based on the manufacturing `Year`. 🧹
- **Feature Engineering:** Encoding categorical variables (e.g., `Fuel_Type`, `Transmission`) for machine learning compatibility. ⚙️
- **Exploratory Data Analysis (EDA):** Visualising the relationship between price and vehicle features. 🔍
- **Model Training & Evaluation:** Comparing the performance of **Linear Regression** and **Random Forest Regressor** to identify the best-fit model. 🤖

## 💡 Key Findings
- **Feature Importance:** `Present_Price` and `Car_Age` are the two most critical drivers of a car's resale value. 🎯
- **Linearity:** The analysis confirms that `Selling_Price` is closely tied to a linear function of `Present_Price` at this dataset's scale. 📉
- **Model Performance:** Linear Regression outperformed the Random Forest Regressor in terms of $R^2$ and RMSE. The simpler Linear Regression model proved to be more efficient, as the Random Forest had relatively limited data to learn robust non-linear splits. 🏆
- **Efficiency:** The study demonstrates that for datasets of this size, complex models may not necessarily provide better results than simpler statistical approaches. ⚖️

## 💻 Requirements
To run the code, ensure you have the following libraries installed:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
