# TCS Stock Market Price Prediction

## Project Overview
This project focuses on predicting the next-day closing price of Tata Consultancy Services (TCS) using historical stock market data and machine learning algorithms.

The project uses Python for data preprocessing, feature engineering, model development and evaluation, along with Power BI for interactive dashboard visualization.

## Objectives
- Analyze historical TCS stock market data.
- Clean and preprocess stock price information.
- Perform feature engineering using technical indicators.
- Develop machine learning models for next-day stock price prediction.
- Evaluate model performance using regression metrics.
- Visualize stock trends and predictions through Power BI.

## Dataset
Historical TCS stock data was collected using Yahoo Finance through the yfinance library.

**Dataset features:**
- Date
- Open
- High
- Low
- Close
- Volume

Additional engineered features:
- Daily Return
- 5-Day Moving Average
- 10-Day Moving Average
- Volatility
- Next-Day Closing Price

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- yfinance
- Power BI

## Machine Learning Models
1. Linear Regression
2. Random Forest Regressor

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 36.8194 | 50.0935 | 0.9736 |
| Random Forest | 283.2405 | 341.5939 | -0.2258 |

Linear Regression achieved better performance on the chronological test dataset.

## Prediction
- Latest observed closing price: ₹2,495.00
- Predicted next trading day closing price: ₹2,501.24

These predictions are experimental estimates and are not guaranteed future market prices.

## Power BI Dashboard
The interactive dashboard includes:
- Latest and predicted stock prices
- Historical stock price trends
- Actual vs predicted price comparison
- Model performance comparison
- Daily stock returns
- Moving average analysis
- Volatility analysis
- Date filtering

## Project Structure

```text
Stock_Market_Prediction/
├── Dataset/
├── Notebook/
├── Dashboard/
└── README.md
```

## Conclusion
The project demonstrates how historical stock market data and machine learning techniques can be used to analyze stock price trends and estimate next-day closing prices.

The results show that Linear Regression performed better than Random Forest on the selected test dataset.

## Disclaimer
This project is developed for educational and internship purposes only. The predictions should not be considered financial or investment advice.