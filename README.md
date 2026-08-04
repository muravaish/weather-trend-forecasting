# Global Weather Trend Forecasting

An end-to-end data science project analyzing the **Global Weather Repository** dataset — covering data cleaning, exploratory analysis, anomaly detection, multi-model time-series forecasting, and advanced climate/environmental/spatial analyses.

Built for the PM Accelerator technical assessment (Advanced track).

---

## 🎯 About PM Accelerator

> **Our Mission:** PM Accelerator is a beacon of guidance for aspiring and experienced Product Managers alike, offering training, education, and job opportunities for Product Managers — creating room for constant improvement and shaping the next generation of PMs. By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders.
>
> — [pmaccelerator.io/about-us](https://www.pmaccelerator.io/about-us)

*(Verify wording against the live site before final submission — organizations occasionally update their mission copy.)*

---

## 📊 Dataset

**Source:** [Global Weather Repository — Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository/code)

- 156,116 rows × 41 columns
- Daily weather + air quality readings for **268 locations across 211 countries**
- Coverage: **2024-05-16 → 2026-07-29** (~2.2 years), refreshed daily
- Features include: temperature, wind, humidity, pressure, precipitation, UV index, visibility, air quality indices (PM2.5, PM10, CO, O3, NO2, SO2), sunrise/sunset, and moon phase data

## 🗂 Repository Structure

```
weather-trend-forecasting/
├── README.md
├── requirements.txt
├── data/
│   ├── GlobalWeatherRepository.csv     # raw source data
│   └── weather_clean.parquet           # cleaned dataset (output of notebook 1)
├── notebooks/
│   ├── 01_data_cleaning_eda.ipynb
│   ├── 02_forecasting_models.ipynb
│   └── 03_advanced_analyses.ipynb
└── outputs/
    ├── figures/                        # all saved chart .png / interactive .html maps
    └── model_comparison_results.csv
```

## ▶️ How to Run

```bash
git clone <this-repo-url>
cd weather-trend-forecasting
pip install -r requirements.txt
jupyter notebook notebooks/01_data_cleaning_eda.ipynb
```

Run the notebooks in order (01 → 02 → 03); notebook 1 saves `weather_clean.parquet`, which 02 and 03 both depend on.

---

## 1️⃣ Data Cleaning & Preprocessing

- Parsed `last_updated` (day-first format) into proper datetime, and derived `date`, `year`, `month`.
- Checked for exact duplicate rows and missing values across all 41 columns (this dataset arrived fully populated, but a group-wise median-imputation step is included so the pipeline generalizes to fresher Kaggle pulls that may have gaps).
- **Outlier detection** via IQR on temperature, precipitation, humidity, wind, and pressure — outliers are *flagged*, not deleted, since global weather extremes (e.g., very high temps or zero humidity in deserts) are frequently real values, not data errors.
- Derived a `continent` column from `country` (via `country_converter`) to enable regional/geographic analysis.
- Min-max scaled a subset of numeric features for modeling comparisons.

## 2️⃣ Exploratory Data Analysis

- Temperature and precipitation distributions (precipitation is heavily zero-inflated, as expected).
- Global daily average temperature trend across the full ~2.2-year window — shows clear, repeating seasonal oscillation.
- Monthly seasonality (pooled across all countries).
- Correlation heatmap across core weather + air-quality variables.

## 3️⃣ Anomaly Detection (Advanced)

Two independent approaches, cross-validated against each other:
- **Isolation Forest** on the global daily temperature series.
- **STL decomposition** (trend/seasonal/residual) + z-score thresholding on residuals.

Both methods flag the same handful of sharp single-day dips. Investigation traced these to days with unusually low station-reporting coverage skewing the daily mean — a **data-coverage anomaly**, not a real climate event. This is called out explicitly as an example of anomaly detection surfacing something for investigation rather than being blindly trusted.

## 4️⃣ Forecasting — Multiple Models + Ensemble (Advanced)

**Task:** forecast global average daily temperature over a 60-day held-out window.

| Model | RMSE | MAE | MAPE (%) |
|---|---|---|---|
| **Ensemble (weighted avg)** | **0.522** | **0.417** | **1.787** |
| Prophet | 0.572 | 0.441 | 1.881 |
| XGBoost (lag features) | 0.585 | 0.505 | 2.201 |
| SARIMA | 0.709 | 0.547 | 2.330 |

- **SARIMA** — order (2,1,2)(1,1,1,7); captures weekly autocorrelation but can't represent the annual cycle directly (a 365-length seasonal order isn't computationally practical for SARIMA), so it drifts on longer horizons.
- **Prophet** — explicit yearly + weekly seasonality; the strongest single model, as expected given the series' dominant annual cycle.
- **XGBoost** — lag (1/2/3/7/14-day) and rolling-mean features, forecast recursively; competitive, captures non-linear interactions, but compounds error across the 60-day recursive horizon.
- **Ensemble** — inverse-RMSE-weighted average of the three. Improves on every individual model and is more robust to any single model having an off day.

**Honest scoping note:** this dataset is a daily snapshot panel (many locations, ~2.2 years each), not a long single-location historical series. Forecasting global-average temperature is a reasonable, well-posed task on this data; per-city long-range forecasting would need substantially more history per location.

## 5️⃣ Advanced / Unique Analyses

- **Climate analysis:** monthly & yearly average temperature by continent — Northern-Hemisphere-dominant regions (Europe, N. America, Asia) show strong seasonal amplitude; equatorial/Southern regions show flatter annual curves.
- **Environmental impact:** correlation of PM2.5/PM10/CO/O3/NO2/SO2 against weather variables. Wind speed shows a weak negative correlation with PM2.5 (dispersion effect); humidity shows a weak positive association with several pollutants. Overall correlations are modest — air quality is driven mainly by local emissions, not captured in a weather dataset.
- **Feature importance:** Random Forest (R² reported in notebook 3) + permutation importance + SHAP summary plot for predicting temperature. `latitude` and `uv_index` dominate, followed by `pressure_mb` and `humidity` — a physically sensible result that validates the model isn't fitting noise.
- **Spatial analysis:** interactive Plotly geo-scatter maps of temperature and PM2.5 by lat/lon (saved as standalone `.html` in `outputs/figures/` — open directly in a browser).
- **Geographical patterns:** boxplots of temperature and PM2.5 by continent, plus top-10 hottest/coolest countries by average temperature.

---

## 🔑 Key Takeaways

1. The dataset shows clean, physically consistent seasonal and geographic patterns, validating its quality for modeling.
2. A small handful of "anomalies" turned out to be data-coverage artifacts rather than real weather events — a useful reminder to investigate before acting on anomaly flags.
3. No single forecasting model dominates outright; ensembling gives a modest but consistent accuracy gain and more robustness.
4. Temperature is overwhelmingly explained by latitude and solar/UV exposure; air quality is a secondary, much noisier signal.

## 🛠 Tech Stack

`pandas` · `numpy` · `matplotlib` / `seaborn` · `scikit-learn` · `statsmodels` (SARIMA, STL) · `prophet` · `xgboost` · `shap` · `plotly` · `country_converter`

## 📹 Demo Video

*(Add your Google Drive / YouTube / Vimeo link here before submission.)*

## 👤 Author

*(Add your name / LinkedIn / contact here.)*
