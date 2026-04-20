# AAPL-Stock-Forecasting-ARIMA-GARCH-Volatility-Analysis
A comprehensive time-series analysis of Apple Inc. (AAPL) stock data comparing classical statistical models (ARIMA) for price direction and GARCH for volatility clustering and risk forecasting.

🚀 Features
Data Acquisition: Automated fetching of historical AAPL data using yfinance.

Statistical Modeling: Implementation of ARIMA(0,1,0) for price direction and GARCH(1,1) for volatility clustering.

Diagnostic Testing: Rigorous testing including:

ADF Test: To check for stationarity.

BDS Test: To detect non-linearity.

ARCH-LM Test: To confirm the presence of ARCH effects.

Volatility Forecasting: Predicting conditional variance for future risk management.

📊 Key Insights from Analysis
Don't just provide code; summarize your findings:

Stationarity: The raw AAPL price was non-stationary (p≈0.97), necessitating first-order differencing (d=1).

Volatility Clustering: The GARCH(1,1) model outperformed ARCH(1), with a significant β coefficient (0.8731), indicating that AAPL has high volatility persistence—risk lingers after a shock.

Model Selection: GARCH(1,1) achieved a lower AIC (8503.11) than the ARCH(1) model (8685.68), making it the superior fit for risk forecasting.

🛠️ Technologies Used
Python: Core programming language.

Libraries: pandas, numpy, matplotlib, statsmodels, arch, yfinance.

📂 Project Structure
Plaintext
├── data/               # Raw and processed stock data (optional)
├── notebooks/          # Stock_Market_Data_Forecasting.ipynb
├── src/                # Python scripts for model definitions (if applicable)
├── results/            # Saved plots (ACF/PACF, GARCH Forecasts)
└── README.md           # Project documentation

3. Technical Summary (Model Comparison)
Include a table to show the progression of your model selection:

Model	Purpose	Key Metric	Finding
ARIMA(0,1,0)	Price Direction	Prob(Q) = 0.07	Residuals behave like a Random Walk.
ARCH(1)	Volatility	AIC = 8685.68	Captured basic "fat tail" behavior.
GARCH(1,1)	Volatility Persistence	AIC = 8503.11	Winner: Captured long-term risk clusters.

Install Requirements: pip install yfinance arch statsmodels pandas matplotlib

Execute: Run the Stock Market Data Forecasting.ipynb notebook to see the step-by-step transformation from raw price to GARCH-forecasted variance.
# Author: Ashutosh Dalal
