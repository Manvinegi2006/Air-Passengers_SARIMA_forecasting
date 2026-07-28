# ✈️ Air Passengers SARIMA Forecasting

## Overview

This project demonstrates Time Series Forecasting using the SARIMA (Seasonal AutoRegressive Integrated Moving Average) model on the famous Air Passengers dataset.

The objective is to analyze historical monthly airline passenger data, identify seasonal patterns and trends, build an accurate SARIMA forecasting model, and predict future passenger traffic.

---

## Features

- Data preprocessing
- Time series visualization
- Trend analysis
- Seasonality detection
- Stationarity testing using Augmented Dickey-Fuller (ADF) Test
- Differencing for stationary data
- SARIMA model implementation
- Future passenger forecasting
- Actual vs Predicted comparison
- Forecast visualization
- Model performance evaluation

---

## Dataset

The dataset contains monthly totals of international airline passengers.

**Columns**

- Month
- Passengers

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn (for evaluation metrics)

---

## Project Workflow

1. Load Dataset
2. Data Cleaning
3. Convert Date Column
4. Visualize Time Series
5. Perform Stationarity Test
6. Apply Differencing
7. Build SARIMA Model
8. Train Model
9. Generate Forecast
10. Evaluate Model
11. Visualize Predictions

---

## SARIMA Model

SARIMA extends the ARIMA model by incorporating seasonal components.

Model Parameters:

- p → AutoRegressive Order
- d → Differencing Order
- q → Moving Average Order
- P → Seasonal AutoRegressive
- D → Seasonal Differencing
- Q → Seasonal Moving Average
- s → Seasonal Period

---

## Results

The model successfully captures:

- Long-term trend
- Seasonal patterns
- Monthly passenger fluctuations

The forecast provides future passenger estimates with confidence intervals.

---

## Project Structure

```
Air-Passengers-SARIMA/
│
├── Air_Passengers_SARIMA.ipynb
├── AirPassengers.csv
├── requirements.txt
├── README.md
└── air_passengers_screenshots(project webapp)
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/air-passengers-sarima-forecasting.git
```

Go to project folder

```bash
cd air-passengers-sarima-forecasting
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

## Requirements

```
pandas
numpy
matplotlib
statsmodels
scikit-learn
jupyter
```

---

## Future Improvements

- Automatic SARIMA parameter tuning
- Hyperparameter optimization
- Interactive forecasting dashboard using Streamlit
- Compare with Prophet and LSTM models
- Deploy the forecasting model as a web application

---

## Learning Outcomes

- Time Series Analysis
- Stationarity Testing
- Seasonal Decomposition
- SARIMA Model Building
- Forecast Evaluation
- Data Visualization
- Predictive Analytics

---

## Author

**Manvi Negi**



---

## License

This project is licensed under the MIT License.
