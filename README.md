# 🌦️ Weather Humidity Forecasting using SARIMAX

A time series forecasting project that predicts **humidity levels for the next 100 days** using a SARIMAX model. The project applies statistical stationarity testing, automated parameter selection via `auto_arima`, and produces a forecast with confidence intervals visualised as a plot.

---

## 📌 Problem Statement

Humidity forecasting is critical for agriculture, urban planning, and climate monitoring. This project builds a robust seasonal time series model to predict future humidity from historical weather data, helping anticipate trends and plan accordingly.

---

## 📂 Dataset

- **File**: `weather_data.csv`
- **Columns**: `date`, `humidity`
- A date-indexed time series of daily humidity readings

---

## ⚙️ Workflow

### 1. Data Loading & Preprocessing
- Loaded weather data from CSV and parsed the `date` column as datetime
- Set `date` as the index for time series operations

### 2. Stationarity Testing — ADF Test
- Applied the **Augmented Dickey-Fuller (ADF)** test to check whether the humidity series is stationary
- If p-value > 0.05 → data is non-stationary → applied first-order differencing before modelling

### 3. Automated Parameter Selection — auto_arima
- Used `pmdarima`'s `auto_arima` with stepwise search to find the optimal SARIMA parameters:
  - Non-seasonal: p (0–3), d=1, q (0–3)
  - Seasonal: P=0, D=1, m=12 (monthly seasonality)
- Printed the best model summary with AIC score

### 4. Model Fitting — SARIMAX
- Fitted a **SARIMAX** model using the optimal parameters from `auto_arima`
- Enforced stationarity and invertibility constraints disabled for flexibility

### 5. Forecasting & Visualisation
- Generated a **100-day ahead forecast** with predicted mean values
- Plotted historical humidity alongside the forecast and **confidence interval band** (shaded region)
- Saved the output plot as `one.png`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data loading & time series indexing |
| statsmodels | ADF test & SARIMAX model |
| pmdarima | auto_arima for automated parameter search |
| Matplotlib | Time series & forecast visualisation |

---

## 📊 Output

- **Best SARIMAX model** selected automatically with optimal (p,d,q)(P,D,Q)m parameters
- **100-day humidity forecast** with:
  - Historical trend line
  - Predicted mean line
  - Confidence interval shaded band

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/kt-keyan/Weather-Humidity-Forecasting.git
cd weather-humidity-forecasting

# 2. Install dependencies
pip install pandas matplotlib statsmodels pmdarima

# 3. Add your dataset
# Place weather_data.csv in the project folder

# 4. Run the notebook
jupyter notebook wether.ipynb
```

---

## 📁 Project Structure

```
weather-humidity-forecasting/
│
├── wether.ipynb          # Main forecasting notebook
├── weather_data.csv      # Input dataset
├── one.png               # Output forecast plot
└── README.md
```

---

## 👤 Author

**Karthikeyan K**  
B.Tech — AI & Data Science, Annai Mira College of Engineering and Technology  
📧 karthikeyank00118@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/karthi-keyan-3b44a32a8/) | [GitHub](https://github.com/kt-keyan)
