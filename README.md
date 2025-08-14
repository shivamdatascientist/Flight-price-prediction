# Flight-price-prediction
Machine Learning project to predict flight ticket prices using EDA, statistical analysis, and regression algorithms. Includes data preprocessing, one-hot encoding, feature selection, and model comparison (Linear Regression, Decision Tree, Random Forest).
<br>
# Flight Price Prediction

## Project Overview
This project predicts the price of flight tickets based on various factors such as airline, departure time, seat class, stops, and days left until departure. The dataset contains around 3 lakh records with 11 features.

We perform **EDA (Exploratory Data Analysis)**, **feature engineering**, and apply multiple regression models to compare performance and identify the best algorithm.

---

## Dataset Information
**Features:**
- Airline: Name of the airline company
- Flight: Flight code
- Source City: City of departure
- Departure Time: Time of departure
- Stops: Number of stops
- Arrival Time: Time of arrival
- Destination City: Destination city
- Class: Seat class (Economy/Business)
- Duration: Travel time (hours)
- Days Left: Days left until departure
- Price: Ticket price (target variable)

---

## Steps Performed
1. **Importing Libraries** – pandas, numpy, matplotlib, seaborn, sklearn
2. **Data Loading & Cleaning** – removed unnecessary columns, handled missing values
3. **EDA** – visualized price variations across features
4. **Encoding** – applied one-hot encoding for categorical variables
5. **Feature Selection** – removed multicollinearity using VIF
6. **Modeling**:
   - Linear Regression  
   - Decision Tree Regressor  
   - Random Forest Regressor
7. **Model Evaluation** – R², MAE, MAPE, MSE, RMSE comparison

---

## Model Performance

| Model                   | R² Score | MAPE (%) | RMSE   |
|-------------------------|----------|----------|--------|
| Linear Regression       | 0.905    | 34.0     | 7259.93|
| Decision Tree Regressor | 0.975    | 7.7      | 3620   |
| Random Forest Regressor | 0.985    | 7.3      | 2824   |

**Random Forest Regressor** gave the best performance.

---

## 📦 Requirements
