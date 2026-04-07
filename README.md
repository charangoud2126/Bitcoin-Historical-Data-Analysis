# Bitcoin Price Prediction using ARIMA

## Project Overview
This project focuses on analyzing historical Bitcoin price data and building a time series forecasting model using the ARIMA algorithm. The goal is to understand price trends and predict future Bitcoin prices based on historical patterns.

## Dataset
The dataset used in this project is publicly available on Kaggle:
https://www.kaggle.com/datasets/mczielinski/bitcoin-historical-data/data

### Dataset Features
- Timestamp
- Open Price
- High Price
- Low Price
- Close Price
- Volume (BTC)
- Volume (Currency)
- Weighted Price

## Objectives
- Perform data cleaning and preprocessing
- Analyze Bitcoin price trends
- Apply time series techniques
- Build ARIMA model for forecasting
- Evaluate model performance

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Project Workflow
1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Time Series Analysis
5. Stationarity Check (ADF Test)
6. ARIMA Model Building
7. Forecasting Future Prices
8. Model Evaluation

## Model Used
- ARIMA (AutoRegressive Integrated Moving Average)

## Key Steps
- Handling missing values
- Converting timestamp to datetime
- Resampling data (if required)
- Checking stationarity
- Differencing to stabilize data
- Parameter tuning (p, d, q)
- Model fitting and prediction

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Results
- Built a time series forecasting model using ARIMA
- Identified trends and patterns in Bitcoin prices
- Generated future price predictions

## Disclaimer
This project is for educational purposes only. Cryptocurrency markets are highly volatile, and predictions may not be reliable for real-world trading.

## Acknowledgements
- Kaggle dataset: https://www.kaggle.com/datasets/mczielinski/bitcoin-historical-data/data
- Open-source Python libraries
