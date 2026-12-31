#  Used Car Price Prediction Using Random Forest Regressor

A machine learning project designed to estimate the resale value of used cars in India based on their specifications, features, and usage history.

The project uses **15,244 CarDekho listings** to develop and evaluate regression models, with Random Forest Regressor as the primary prediction algorithm. It also explores feature engineering and hyperparameter optimization to improve prediction accuracy.

##  Project Overview

Estimating the resale price of a used car can be challenging because its value depends on several factors, including its age, engine capacity, mileage, power, brand, and other specifications.

This project applies machine learning techniques to historical used-car listings to build a predictive model capable of estimating reasonable selling prices.

### Models Implemented

- **Linear Regression:** Baseline model for establishing initial prediction performance.
- **Random Forest (Default):** Ensemble regression model using default hyperparameters.
- **Random Forest (Tuned):** Optimized Random Forest model using randomized hyperparameter search and cross-validation.

##  Model Performance

The models were evaluated on **3,049 previously unseen car listings**.

| Model | R² Score | MAE (₹) | RMSE (₹) | MAPE |
|:---|---:|---:|---:|---:|
| Linear Regression | 0.744 | 129,916 | 394,215 | 15.7% |
| Random Forest (Default) | 0.933 | 94,002 | 202,411 | 12.6% |
| **Random Forest (Tuned)** | **0.936** | **92,129** | **197,382** | **12.4%** |

The tuned Random Forest model delivers the best overall performance, achieving an R² score of **0.936** and reducing prediction errors compared with the baseline models.

##  Key Findings

The analysis identifies several important factors influencing used-car prices.

### Major Price Influencing Factors

- **Engine Power:** Vehicles with higher engine power generally command higher prices.
- **Car Model:** The specific model and its market demand play an important role in determining resale value.
- **Vehicle Age:** Older vehicles generally have lower resale values.

### Additional Observations

- Seller type, fuel type, and seating capacity contribute relatively little additional predictive information once the major features are considered.
- Percentage prediction error is comparatively higher for vehicles priced below ₹3 lakh.
- The Random Forest model captures nonlinear relationships between vehicle characteristics and selling prices more effectively than the Linear Regression baseline.

##  Visualizations

The following visualizations illustrate model predictions and the relative contribution of different vehicle features.

### Actual vs Predicted Prices

![Actual vs Predicted Prices](images/actual_vs_predicted.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

##  Project Workflow

The project follows a structured machine learning workflow.

1. **Data Cleaning:** Removing 167 duplicate listings, correcting invalid seating values, and extracting numerical values from specification columns.
2. **Exploratory Data Analysis (EDA):** Studying relationships between selling prices and vehicle age, engine power, brand, fuel type, and transmission.
3. **Data Splitting:** Dividing the dataset into training and testing sets using an 80:20 ratio.
4. **Feature Engineering:** Applying target encoding for brand and model, one-hot encoding, usage and power ratios, and logarithmic transformation of the target variable.
5. **Baseline Development:** Training Linear Regression and default Random Forest models for initial comparison.
6. **Hyperparameter Optimization:** Applying randomized search with cross-validation and optimizing the number of trees.
7. **Model Evaluation:** Comparing R², MAE, RMSE, MAPE, and prediction errors across different price ranges.
8. **Price Prediction:** Implementing a `predict_price()` function that accepts raw vehicle specifications, including values such as `"1197 CC"`.

##  Technologies Used

| Technology | Purpose |
|:---|:---|
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Regression, preprocessing, and model optimization |
| Jupyter Notebook | Interactive development and analysis |

##  Project Structure

```text
Used-Car-Price-Prediction-using-Random-Forest-Regressor/
│
├── data/
│   └── car_data.csv
│
├── notebooks/
│   └── used_car_price_random_forest.ipynb
│
├── images/
│   ├── actual_vs_predicted.png
│   └── feature_importance.png
│
├── requirements.txt
│
└── README.md
