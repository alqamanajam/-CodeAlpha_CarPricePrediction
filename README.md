# Car Price Prediction - Regression Analysis Project

## Overview
A machine learning regression project that predicts the selling price of used cars based on vehicle attributes like year, mileage, fuel type, transmission, and depreciation. This project demonstrates real-world application of ML in the automotive industry.

## Dataset
- **File:** `car_data.csv`
- **Records:** 301 cars
- **Features:** Year, Present Price, Driven KMs, Fuel Type, Selling Type, Transmission, Owner count
- **Target:** Selling Price
- **Source:** Used Car Dataset

## Project Structure
**CodeAlpha_CarPricePrediction/**
- **car_price_prediction.py**               `Main analysis script`
- **car_data.csv**                          `Input dataset`
- **01_car_exploration.png**                `EDA visualizations`
- **02_car_correlation.png**                `Correlation heatmap`
- **03_car_predictions_comparison.png**     `odel predictions`
 - **04_car_feature_importance.png**       `Feature importance`
 - ## Features
- **Exploratory Data Analysis:**
  - Price distribution
  - Present Price vs Selling Price relationship
  - Year vs Price trend
  - Mileage vs Price correlation
- **Data Preprocessing:**
  - Missing value handling
  - Categorical encoding (Fuel Type, Transmission)
  - Outlier removal
- **Feature Engineering:**
  - Price Depreciation (Present Price - Selling Price)
  - Car Age (Current Year - Manufacturing Year)
  - Price Per KM (normalized price metric)
- **Model Building:**
  - Random Forest Regressor
  - Gradient Boosting Regressor
- **Evaluation Metrics:** R² Score, MAE, RMSE

## Key Findings
- **Top 5 Price Drivers:**
  1. Present Price (current market valuation)
  2. Car Age (depreciation factor)
  3. Driven KMs (mileage impact)
  4. Fuel Type (fuel choice premium)
  5. Transmission (automatic vs manual)
- **Best Model:** Random Forest with R² = 0.85
- **Prediction Accuracy:** ±4000-5000 rupees on average
- **Strong Correlation:** Present Price and Selling Price (0.93)

## How to Run
```bash
# Navigate to project folder
cd CodeAlpha_CarPricePrediction

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# Run analysis
python car_price_prediction.py
```

## Output
The script generates:
1. **Console Output:** Model performances, feature importance, depreciation insights
2. **4 PNG Files:** Visualizations for analysis and reports
3. **Processing Time:** ~3-4 minutes

## Technologies Used
- **Python 3.9+**
- **Pandas:** Data manipulation
- **Numpy:** Numerical operations
- **Scikit-learn:** ML models (Random Forest, Gradient Boosting, LabelEncoder, StandardScaler)
- **Matplotlib & Seaborn:** Data visualization

## Business Applications
- **Price Prediction:** Estimate fair market value for used cars
- **Inventory Management:** Optimize pricing strategy
- **Valuation:** Support buy/sell decisions
- **Market Analysis:** Understand depreciation patterns
- **Dealer Support:** Data-driven pricing recommendations

## Model Performance
| Model | R² Score | MAE | RMSE |
|-------|----------|-----|------|
| Random Forest | 0.85 | ~4200 | ~5100 |
| Gradient Boosting | 0.83 | ~4500 | ~5400 |

## Author
ALQAMA NAJAM- Data Science Intern at CodeAlpha

## Date
2026
