# 🌦️ Weather Humidity Forecasting using SARIMAX

A time series forecasting project that predicts humidity levels for the next 100 days using historical weather data. Built using SARIMAX with automated parameter selection via auto_arima.

---

## Problem Statement

Predict future humidity levels using historical weather data to understand trends and seasonal patterns.

---

## Dataset

- **File**: `weather_data.csv`
- **Columns**: `date`, `humidity`
- A date-indexed time series of daily humidity readings

---

## Workflow

### 1. Data Loading & Preprocessing
- Loaded weather data from CSV and parsed the `date` column as datetime
- Set `date` as the index for time series operations
- Handled missing values using time-based interpolation

### 2. Exploratory Data Analysis
- Computed basic statistics (mean, std, min, max)
- Plotted full historical humidity trend
- Visualised distribution with mean and median markers

### 3. Seasonal Decomposition
- Decomposed the series into Trend, Seasonality, and Residuals using an additive model
- Identified repeating seasonal cycles and long-term trend direction

### 4. Stationarity Testing — ADF Test
- Applied the Augmented Dickey-Fuller (ADF) test to check for a unit root
- p-value > 0.05 → non-stationary → applied first-order differencing
- Confirmed stationarity after differencing before modelling

### 5. Train / Test Split
- Split data 80% train / 20% test to evaluate model on unseen data

### 6. Automated Parameter Selection — auto_arima
- Used `pmdarima`'s `auto_arima` with stepwise search
- Parameters searched: p (1–3), d=1, q (1–3), seasonal m=12, D=1
- Best model selected based on lowest AIC score

### 7. SARIMAX Model Training
- Fitted SARIMAX using the best parameters from auto_arima
- Trained on the 80% training split first for evaluation

### 8. Model Evaluation
- Predicted on the 20% held-out test set
- Evaluated using **RMSE** and **MAE**
- Model also selected using **AIC score** during auto_arima — lower AIC = better fit

### 9. 100-Day Forecast
- Retrained on the full dataset for maximum accuracy
- Generated 100-day ahead forecast with 95% confidence intervals

---

## Output

- Generated a 100-day humidity forecast using SARIMAX
- Forecast shows seasonal patterns with gradual variation over time
- Confidence interval widens over longer horizons, correctly reflecting increasing uncertainty
- Four plots saved: EDA overview, seasonal decomposition, test evaluation, and final forecast

---

## Model Evaluation

| Metric | Description |
|--------|-------------|
| RMSE | Root Mean Squared Error on 20% test set |
| MAE | Mean Absolute Error on 20% test set |
| AIC | Used by auto_arima for model selection — lower is better |

---

## Key Learnings

- Time series data often requires differencing to achieve stationarity before modelling
- Seasonal patterns significantly affect forecasting accuracy — ignoring them leads to poor predictions
- auto_arima simplifies parameter tuning but understanding each parameter still matters
- Confidence intervals widen over time — a reminder that long-range forecasts carry more uncertainty

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data loading & time series indexing |
| statsmodels | ADF test, seasonal decomposition & SARIMAX |
| pmdarima | auto_arima for automated parameter search |
| scikit-learn | RMSE & MAE evaluation metrics |
| Matplotlib | Visualisation |

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/kt-keyan/Weather-Humidity-Forecasting.git
cd weather-humidity-forecasting

# 2. Install dependencies
pip install pandas matplotlib statsmodels pmdarima scikit-learn

# 3. Add your dataset
# Place weather_data.csv in the project folder

# 4. Run the notebook
jupyter notebook weather_humidity_forecasting.ipynb
```

---

## Project Structure

```
weather-humidity-forecasting/
│
├── weather_humidity_forecasting.ipynb   # Main forecasting notebook
├── weather_data.csv                     # Input dataset
├── humidity_eda.png                     # EDA plot
├── seasonal_decomposition.png           # Decomposition plot
├── test_evaluation.png                  # Test set prediction plot
├── humidity_forecast.png                # Final 100-day forecast plot
└── README.md
```

---

## Author

**Karthikeyan K**
B.Tech — AI & Data Science, Annai Mira College of Engineering and Technology
📧 karthikeyank00118@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/karthi-keyan-3b44a32a8/) | [GitHub](https://github.com/kt-keyan)
