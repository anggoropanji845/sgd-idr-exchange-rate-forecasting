# SGD/IDR Exchange Rate Forecasting
### Historical Analysis and Three-Year Forecasting Using Time Series Models

**Project Category:** Data Science | Time Series Forecasting | Financial Analytics  
**Data Source:** Investing.com  
**Observation Period:** January 2010 – December 2026  
**Data Frequency:** Monthly  
**Primary Forecasting Model:** Holt Exponential Smoothing  
**Tools:** Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, Statsmodels, Scikit-learn, XGBoost

---

# 🇮🇩 VERSI BAHASA INDONESIA

## 1. Latar Belakang

Project ini berangkat dari kebutuhan untuk memahami pergerakan nilai tukar Dolar Singapura (SGD) terhadap Rupiah Indonesia (IDR) sebelum melakukan konversi sebagian dana dari IDR ke SGD.

Alih-alih hanya mengandalkan pengamatan terhadap nilai tukar saat ini, project ini mencoba memanfaatkan data historis untuk menganalisis tren, volatilitas, dan pola pergerakan kurs SGD/IDR.

Dengan menggunakan pendekatan time series forecasting, project ini mengevaluasi beberapa model statistik dan machine learning untuk menghasilkan proyeksi nilai tukar hingga tiga tahun ke depan.

Project ini merupakan implementasi analisis data yang menghubungkan kebutuhan finansial pribadi dengan penerapan Data Science.

## 2. Business Problem

Perubahan nilai tukar SGD/IDR memengaruhi jumlah SGD yang dapat diperoleh dari sejumlah dana dalam Rupiah.

Ketika nilai SGD/IDR meningkat, biaya yang dibutuhkan untuk membeli satu SGD menjadi lebih besar. Sebaliknya, ketika nilai tukar menurun, konversi IDR ke SGD menjadi relatif lebih murah.

Permasalahan yang ingin dieksplorasi:

- Bagaimana tren historis SGD/IDR sejak 2010?
- Bagaimana karakteristik volatilitas nilai tukar?
- Model forecasting apa yang memberikan performa terbaik pada data pengujian?
- Bagaimana proyeksi SGD/IDR untuk tiga tahun mendatang?
- Bagaimana hasil forecasting dapat digunakan sebagai bahan pertimbangan dalam perencanaan konversi mata uang?

## 3. Project Objectives

1. Menganalisis tren historis SGD/IDR.
2. Melakukan exploratory data analysis (EDA) untuk memahami karakteristik time series.
3. Menguji stationarity menggunakan Augmented Dickey-Fuller (ADF) Test.
4. Mengembangkan dan membandingkan model forecasting statistik dan machine learning.
5. Mengevaluasi performa model menggunakan MAE, RMSE, dan MAPE.
6. Menghasilkan proyeksi SGD/IDR selama tiga tahun dengan interval prediksi enam bulan.
7. Menginterpretasikan hasil forecasting sebagai informasi pendukung perencanaan konversi IDR ke SGD.

## 4. Dataset Description

Dataset diperoleh dari Investing.com dan mencakup nilai tukar SGD/IDR dengan frekuensi bulanan.

| Atribut | Keterangan |
|---|---|
| Source | Investing.com |
| Start Date | January 2010 |
| End Date | December 2026 |
| Frequency | Monthly |
| Total Observations | 204 |
| File Format | CSV |
| Missing Values | None identified during initial validation |

### Data Dictionary

| Column | Description |
|---|---|
| Tanggal | Observation date |
| Terakhir | Closing exchange rate |
| Pembukaan | Opening exchange rate |
| Tertinggi | Highest exchange rate |
| Terendah | Lowest exchange rate |
| Perubahan% | Monthly percentage change |

The target variable used in forecasting is `Terakhir` (closing exchange rate).

All exchange rate values are expressed in full IDR units per SGD after numerical scale correction during preprocessing.

## 5. Data Preprocessing

Data preprocessing was conducted using Microsoft Excel and Python.

The main steps included:

1. Checking dataset structure and column consistency.
2. Standardizing date format to DD/MM/YYYY.
3. Converting exchange rate columns into numeric values.
4. Converting monthly percentage changes into numerical format.
5. Correcting the numerical scale of exchange rate values.
6. Checking missing values and duplicate observations.
7. Sorting observations chronologically.
8. Converting the date column into a datetime index.

The original dataset was preserved while a corrected analytical dataset was created for subsequent experiments.

## 6. Exploratory Data Analysis (EDA)

EDA was performed to understand the historical characteristics of SGD/IDR.

The analysis included:

- Historical exchange rate trend.
- Monthly percentage returns.
- Twelve-month rolling mean.
- Twelve-month rolling volatility.
- Monthly return distribution.
- Calendar-month seasonality.
- Augmented Dickey-Fuller stationarity test.

### Key EDA Findings

**Historical Trend**

The SGD/IDR exchange rate exhibited a long-term upward trend during the observation period.

**Monthly Returns**

Monthly returns fluctuated around zero, with several periods showing substantial positive and negative movements.

**Volatility**

Rolling standard deviation indicated time-varying volatility, with notable increases during certain historical periods.

**Seasonality**

Monthly return distributions did not provide sufficient evidence of consistent calendar-month seasonality.

**Stationarity Test**

The ADF test produced the following results:

| Series | ADF Statistic | p-value | Conclusion |
|---|---:|---:|---|
| Original Series | -0.2509 | 0.9322 | Non-stationary |
| First Differenced | -15.3915 | approximately 0.0000 | Stationary |

The original exchange rate series was non-stationary, while its first-differenced series was stationary according to the ADF test.

## 7. Modeling Methodology

Four forecasting approaches were explored.

### A. Baseline Forecasting

**Naive Forecast**

Uses the latest observed exchange rate as the forecast for the next month.

**Seasonal Naive**

Uses the exchange rate from the corresponding month in the previous year.

These methods were used as benchmark models to evaluate whether more complex algorithms provided meaningful improvements.

### B. ARIMA

Autoregressive Integrated Moving Average was used as a statistical forecasting approach.

Candidate parameters were evaluated through grid search:

- p: 0–3
- d: 1
- q: 0–3

The selected configuration was ARIMA(0,1,0), which is mathematically equivalent to a random walk without drift.

### C. Exponential Smoothing (ETS)

Three configurations were evaluated:

- Simple Exponential Smoothing (SES).
- Holt Linear Trend.
- Damped Holt Trend.

Holt Linear Trend was included to evaluate the contribution of a trend component in forecasting.

### D. XGBoost

XGBoost Regressor was evaluated as a machine learning approach.

Features included:

- Lag features: 1, 2, 3, 6, and 12 months.
- Rolling means: 3, 6, and 12 months.
- Rolling standard deviations: 3, 6, and 12 months.

Three configurations with different model complexities were compared.

## 8. Model Evaluation

The dataset was divided chronologically:

| Dataset | Period | Observations |
|---|---|---:|
| Training | Jan 2010 – Oct 2021 | 142 |
| Validation | Nov 2021 – May 2024 | 31 |
| Testing | Jun 2024 – Dec 2026 | 31 |

The evaluation metrics were:

- **MAE:** Mean Absolute Error.
- **RMSE:** Root Mean Squared Error.
- **MAPE:** Mean Absolute Percentage Error.

### Validation Results

| Model | MAE (IDR) | RMSE (IDR) | MAPE |
|---|---:|---:|---:|
| Naive Forecast | 120.58 | 170.73 | 1.072% |
| ARIMA(0,1,0) | 120.58 | 170.73 | 1.072% |
| Holt | 121.53 | 172.22 | 1.083% |
| Damped Holt | 124.23 | 175.91 | 1.105% |
| SES | 125.41 | 177.27 | 1.114% |
| XGBoost Medium | 241.64 | 339.59 | 2.110% |
| XGBoost Regularized | 266.86 | 362.28 | 2.326% |
| Seasonal Naive | 418.10 | 529.23 | 3.673% |
| XGBoost Shallow | 424.13 | 511.28 | 3.710% |

Naive Forecast achieved the lowest MAE on the validation set.

### Final Test Results

| Model | MAE (IDR) | RMSE (IDR) | MAPE |
|---|---:|---:|---:|
| Holt | **137.88** | **172.74** | **1.0671%** |
| Naive Forecast | 147.52 | 181.83 | 1.1379% |
| XGBoost Medium | 415.76 | 476.22 | 3.1636% |

Holt achieved the lowest MAE and RMSE on the test period.

Its MAE was approximately 6.53% lower than the Naive Forecast MAE on the test set.

### Model Selection

Holt Exponential Smoothing was selected as the primary model for the three-year forecasting experiment based on its performance on the test period.

However, Naive Forecast remained a competitive benchmark.

The results also demonstrated that XGBoost did not outperform the simpler statistical approaches under the experimental setup and dataset size.

**Methodological note:** The test results were subsequently used to choose the model for the final forecasting exercise. Therefore, the test period should be interpreted as a historical holdout evaluation rather than a completely untouched final benchmark. An additional independent future evaluation would be required for stronger evidence of generalization.

## 9. Three-Year Forecasting Results (2027–2029)

Holt Exponential Smoothing was fitted using the complete historical dataset to generate a 36-month forecast.

Forecast results were extracted at six-month intervals.

| Forecast Date | Horizon | Predicted SGD/IDR |
|---|---:|---:|
| June 2027 | 6 months | 14,378.30 |
| December 2027 | 12 months | 14,600.69 |
| June 2028 | 18 months | 14,823.08 |
| December 2028 | 24 months | 15,045.46 |
| June 2029 | 30 months | 15,267.85 |
| December 2029 | 36 months | 15,490.24 |

### Forecast Interpretation

The Holt model projects an upward trajectory in SGD/IDR over the next three years.

An increase in SGD/IDR means that more Indonesian Rupiah would be required to purchase one Singapore Dollar, assuming other transaction conditions remain unchanged.

These projections are statistical estimates based on historical trends and should not be interpreted as guaranteed future exchange rates.

## 10. Business Insights

The project provides several insights:

1. Historical SGD/IDR movements show a long-term upward trend.
2. The original exchange rate series is non-stationary.
3. Simple forecasting approaches can be highly competitive against more complex algorithms.
4. Holt Exponential Smoothing achieved the best MAE on the test period.
5. XGBoost did not provide a performance advantage under the current experimental conditions.
6. Three-year projections can provide a reference scenario for planning future currency conversion.

The findings can help frame IDR-to-SGD conversion planning, but they do not establish an optimal purchase date or guarantee financial returns.

## 11. Limitations

Several limitations should be considered:

- The dataset contains only 204 monthly observations.
- Forecasting models rely primarily on historical exchange rate information.
- Macroeconomic variables, interest rates, inflation, monetary policy, and geopolitical events were not incorporated.
- The Holt model extrapolates a historical linear trend, which may not persist over a three-year horizon.
- Long-term forecast uncertainty can increase substantially with the forecast horizon.
- Transaction spreads and currency conversion fees are not included.
- Prediction intervals were not implemented in the current forecasting output.
- The test set was used during the final model selection process.

Future development could incorporate macroeconomic variables, additional forecasting models, prediction intervals, and independent future backtesting.

## 12. Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- XGBoost
- GitHub

## 13. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload the dataset or update its file path.
5. Execute the notebook sequentially.

Install dependencies:

```bash
pip install -r requirements.txt
```

## 14. Disclaimer

This project is developed for educational, analytical, and portfolio purposes.

Forecasts are based on historical data and statistical modeling assumptions. They do not guarantee future exchange rate movements and should not be considered financial or investment advice.

---

# 🇬🇧 ENGLISH VERSION

## 1. Background

This project originated from a personal financial planning question: how can historical SGD/IDR exchange rate data be used to better understand currency movements before converting a portion of Indonesian Rupiah (IDR) savings into Singapore Dollars (SGD)?

Rather than relying solely on the current exchange rate, this project applies time series analysis and forecasting techniques to examine historical trends, volatility, and potential future exchange rate movements.

Several statistical and machine learning models are evaluated to generate exchange rate projections over a three-year horizon.

The project connects a practical currency conversion planning problem with the application of Data Science.

## 2. Business Problem

Changes in the SGD/IDR exchange rate directly affect how much Singapore Dollar can be obtained from a given amount of Indonesian Rupiah.

An increase in SGD/IDR means that more IDR is required to purchase one SGD, while a decrease makes SGD relatively cheaper in IDR terms.

This project explores the following questions:

- What historical trends characterize SGD/IDR movements?
- How does exchange rate volatility change over time?
- Which forecasting model performs best during the evaluation period?
- What are the projected SGD/IDR values over the next three years?
- How can forecasting results support currency conversion planning?

## 3. Project Objectives

1. Analyze historical SGD/IDR exchange rate movements.
2. Perform exploratory data analysis to understand time series characteristics.
3. Evaluate stationarity using the Augmented Dickey-Fuller test.
4. Develop and compare statistical and machine learning forecasting models.
5. Evaluate model performance using MAE, RMSE, and MAPE.
6. Generate three-year exchange rate projections at six-month intervals.
7. Interpret forecasting results as supporting information for IDR-to-SGD currency conversion planning.

## 4. Dataset Description

The dataset was obtained from Investing.com and contains monthly SGD/IDR exchange rate observations.

| Attribute | Description |
|---|---|
| Source | Investing.com |
| Start Date | January 2010 |
| End Date | December 2026 |
| Frequency | Monthly |
| Total Observations | 204 |
| File Format | CSV |
| Missing Values | None identified during initial validation |

### Data Dictionary

| Column | Description |
|---|---|
| Tanggal | Observation date |
| Terakhir | Closing exchange rate |
| Pembukaan | Opening exchange rate |
| Tertinggi | Highest exchange rate |
| Terendah | Lowest exchange rate |
| Perubahan% | Monthly percentage change |

The target variable is `Terakhir`, representing the closing SGD/IDR exchange rate.

All exchange rate values are expressed in full IDR units per SGD after numerical scale correction during preprocessing.

## 5. Data Preprocessing

Data preprocessing was performed using Microsoft Excel and Python.

The main procedures included:

1. Checking dataset structure and column consistency.
2. Standardizing the date format to DD/MM/YYYY.
3. Converting exchange rate columns into numeric values.
4. Converting monthly percentage changes into numerical format.
5. Correcting the numerical scale of exchange rate values.
6. Checking missing values and duplicate observations.
7. Sorting observations chronologically.
8. Converting the date column into a datetime index.

The original dataset was preserved while a corrected analytical dataset was prepared for modeling.

## 6. Exploratory Data Analysis (EDA)

EDA was conducted to understand historical SGD/IDR behavior.

The analysis included:

- Historical exchange rate trends.
- Monthly percentage returns.
- Twelve-month rolling mean.
- Twelve-month rolling volatility.
- Monthly return distribution.
- Calendar-month seasonality.
- Augmented Dickey-Fuller stationarity testing.

### Key Findings

**Historical Trend:** The SGD/IDR exchange rate demonstrated a long-term upward trend throughout the observation period.

**Monthly Returns:** Monthly returns fluctuated around zero, with several periods showing substantial positive and negative movements.

**Volatility:** Rolling standard deviation indicated time-varying volatility, with notable increases during specific historical periods.

**Seasonality:** Monthly return distributions did not provide sufficient evidence of consistent calendar-month seasonality.

**Stationarity:** The original series was non-stationary, while the first-differenced series was stationary according to the ADF test.

| Series | ADF Statistic | p-value | Conclusion |
|---|---:|---:|---|
| Original Series | -0.2509 | 0.9322 | Non-stationary |
| First Differenced | -15.3915 | approximately 0.0000 | Stationary |

## 7. Modeling Methodology

Four forecasting approaches were explored.

### A. Baseline Forecasting

- Naive Forecast: Uses the most recent observed value as the next-period prediction.
- Seasonal Naive: Uses the corresponding value from the previous year.

These methods served as benchmark forecasting approaches.

### B. ARIMA

Autoregressive Integrated Moving Average was evaluated using grid search.

Candidate parameters:

- p: 0–3
- d: 1
- q: 0–3

The selected configuration was ARIMA(0,1,0), mathematically equivalent to a random walk without drift.

### C. Exponential Smoothing (ETS)

Three configurations were evaluated:

- Simple Exponential Smoothing.
- Holt Linear Trend.
- Damped Holt Trend.

### D. XGBoost

XGBoost Regressor was evaluated using historical lag features and rolling statistics.

The engineered features included lag values at 1, 2, 3, 6, and 12 months, rolling means, and rolling standard deviations.

Three configurations with different model complexities were compared.

## 8. Model Evaluation

The dataset was divided chronologically:

| Dataset | Period | Observations |
|---|---|---:|
| Training | Jan 2010 – Oct 2021 | 142 |
| Validation | Nov 2021 – May 2024 | 31 |
| Testing | Jun 2024 – Dec 2026 | 31 |

Evaluation metrics:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- Mean Absolute Percentage Error (MAPE).

### Validation Results

| Model | MAE (IDR) | RMSE (IDR) | MAPE |
|---|---:|---:|---:|
| Naive Forecast | 120.58 | 170.73 | 1.072% |
| ARIMA(0,1,0) | 120.58 | 170.73 | 1.072% |
| Holt | 121.53 | 172.22 | 1.083% |
| Damped Holt | 124.23 | 175.91 | 1.105% |
| SES | 125.41 | 177.27 | 1.114% |
| XGBoost Medium | 241.64 | 339.59 | 2.110% |
| XGBoost Regularized | 266.86 | 362.28 | 2.326% |
| Seasonal Naive | 418.10 | 529.23 | 3.673% |
| XGBoost Shallow | 424.13 | 511.28 | 3.710% |

Naive Forecast achieved the lowest validation MAE.

### Final Test Results

| Model | MAE (IDR) | RMSE (IDR) | MAPE |
|---|---:|---:|---:|
| Holt | **137.88** | **172.74** | **1.0671%** |
| Naive Forecast | 147.52 | 181.83 | 1.1379% |
| XGBoost Medium | 415.76 | 476.22 | 3.1636% |

Holt achieved the lowest MAE and RMSE on the test period.

Its MAE was approximately 6.53% lower than the Naive Forecast MAE.

### Model Selection

Holt Exponential Smoothing was selected as the primary model for the three-year forecasting experiment based on its performance on the test period.

Naive Forecast remained a competitive benchmark, while XGBoost did not outperform the simpler statistical approaches under the experimental conditions.

**Methodological note:** The test results were subsequently used to select the model for final forecasting. Therefore, the test period should be interpreted as a historical holdout evaluation rather than a completely untouched final benchmark. An independent future evaluation would be required to establish stronger evidence of generalization.

## 9. Three-Year Forecasting Results (2027–2029)

Holt Exponential Smoothing was fitted using the complete historical dataset to generate a 36-month forecast.

Forecast values were extracted at six-month intervals.

| Forecast Date | Horizon | Predicted SGD/IDR |
|---|---:|---:|
| June 2027 | 6 months | 14,378.30 |
| December 2027 | 12 months | 14,600.69 |
| June 2028 | 18 months | 14,823.08 |
| December 2028 | 24 months | 15,045.46 |
| June 2029 | 30 months | 15,267.85 |
| December 2029 | 36 months | 15,490.24 |

### Forecast Interpretation

The model projects an upward trajectory in SGD/IDR over the next three years.

An increase in the exchange rate indicates that more Indonesian Rupiah would be required to purchase one Singapore Dollar, assuming other transaction conditions remain unchanged.

These values represent statistical projections based on historical trends, not guaranteed future exchange rates.

## 10. Business Insights

The project provides several key insights:

1. Historical SGD/IDR movements demonstrate a long-term upward trend.
2. The original exchange rate series is non-stationary.
3. Simple forecasting approaches can be highly competitive against complex algorithms.
4. Holt Exponential Smoothing achieved the best MAE on the test period.
5. XGBoost did not provide a performance advantage under the current experimental setup.
6. Three-year projections provide a reference scenario for future currency conversion planning.

These findings can support currency conversion planning but do not establish an optimal purchase date or guarantee financial returns.

## 11. Limitations

- The dataset contains only 204 monthly observations.
- Models primarily rely on historical exchange rate information.
- Macroeconomic indicators, interest rates, inflation, monetary policy, and geopolitical factors were not incorporated.
- Holt extrapolates a historical linear trend that may not persist over a three-year horizon.
- Forecast uncertainty can increase substantially over longer horizons.
- Currency conversion spreads and transaction fees are not included.
- Prediction intervals were not implemented in the current forecasting output.
- The test set was used during the final model selection process.

Future improvements may include macroeconomic variables, additional forecasting models, prediction intervals, and independent future backtesting.

## 12. Tools & Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- XGBoost
- GitHub

## 13. How to Run the Project

1. Clone or download the repository.
2. Install the required dependencies.
3. Open the notebook using Google Colab or Jupyter Notebook.
4. Upload the dataset or configure the dataset path.
5. Execute the notebook sequentially.

Install dependencies:

```bash
pip install -r requirements.txt
```

## 14. Disclaimer

This project is intended for educational, analytical, and portfolio purposes.

Forecasts are based on historical observations and statistical modeling assumptions. They do not guarantee future exchange rate movements and should not be considered financial or investment advice.

---

**Author:** Anggoro Panji Sulistyo  
**Project:** SGD/IDR Exchange Rate Forecasting  
**Field:** Data Science | Time Series Forecasting
