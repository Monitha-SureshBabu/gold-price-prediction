# Gold Price Prediction up to Year 2035

Forecasting Indian gold prices (INR per troy ounce) using regression-based 
Predictive Analytics, applied to 80 years of historical data (1947–2026).

## What it does
- Analyzes 80 years of annual gold price data to model long-term price trends
- Compares Linear Regression (baseline) against Polynomial Regression 
  (degree 3) to capture non-linear, exponential growth patterns
- Evaluates both models using R² (coefficient of determination) and 
  Mean Absolute Error (MAE)

## Results
- Linear Regression: R² = 0.4053, predicted ₹1,39,207/ounce by 2035 
  (unrealistically low)
- Polynomial Regression (degree 3): R² = 0.8210, MAE = ₹19,030, predicted 
  ₹4,92,633/ounce by 2035 (aligns with current market trends)
- Polynomial Regression is significantly more suitable for financial 
  time-series data exhibiting non-linear, exponential growth

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Google Colab

## Author
Monitha S — B.Tech CSE (Data Science), Presidency University, Bengaluru
