# Victoria Fuel Price Time Series Analysis

## Overview

This project applies statistical modelling and time series analysis to study monthly average retail gasoline and fuel oil prices in Victoria, Canada.

The analysis examines historical fuel price data from January 1999 to September 2023 and uses ARIMA modelling to understand price dynamics, evaluate trends, check stationarity, and produce short-term forecasts.

This was completed as an undergraduate statistical modelling project and demonstrates foundational skills in time series analysis, statistical diagnostics, and forecasting using R.

## Project Objective

The main objective of this project is to analyse historical fuel price movements in Victoria and build a suitable time series model for short-term forecasting.

The project focuses on:

* Understanding long-term fuel price trends
* Identifying non-stationarity in the original time series
* Applying transformations to create a stationary series
* Using ACF and PACF plots for model identification
* Fitting and evaluating ARIMA models
* Forecasting the next 10 monthly observations
* Interpreting model limitations in the context of volatile energy markets

## Dataset

The dataset contains monthly average retail prices for gasoline and fuel oil in Victoria, Canada.

The data was sourced from Statistics Canada and covers:

* **Location:** Victoria, Canada
* **Time period:** January 1999 to September 2023
* **Frequency:** Monthly
* **Fuel type:** Regular unleaded gasoline at self-service filling stations
* **Unit:** Cents per litre

## Methodology

### 1. Time Series Visualisation

The project begins by plotting the original monthly fuel price series.

The original time series showed strong fluctuations and an upward long-term trend. This indicated that the series was not stationary and required transformation before ARIMA modelling.

The analysis also highlighted major price movements, including:

* A drop during the 2008 financial crisis
* A decline during the early COVID-19 period in 2020
* A sharp increase around 2022

### 2. Time Series Decomposition

The series was decomposed into trend, seasonal, and random components.

This helped separate the long-term movement in fuel prices from recurring seasonal patterns and irregular fluctuations. The decomposition showed that long-term market changes and irregular shocks both contributed to fuel price behaviour.

### 3. Autocorrelation Analysis

The autocorrelation function was used to examine how fuel prices relate to previous observations.

The ACF plot showed slow decay, which suggested that the original series was non-stationary and needed differencing before model fitting.

### 4. Transformation and Stationarity

The project tested transformations to make the time series stationary.

A log transformation alone did not sufficiently remove the trend, so the analysis applied first differencing after the log transformation.

The transformed series was then tested using the KPSS stationarity test. The result suggested that the transformed series was suitable for ARIMA modelling.

### 5. ARIMA Model Selection

ACF and PACF plots of the transformed series were used to guide model selection.

The project started with an ARIMA(1,1,1) model and then compared alternative specifications by adjusting the autoregressive and moving-average orders.

The selected model was:

[
ARIMA(5,1,1)
]

Although an ARIMA(3,1,7) model had a slightly lower AIC, it was considered more complex and potentially overfitted. The ARIMA(5,1,1) model was selected as a more balanced model.

### 6. Model Diagnostics

Residual diagnostics were used to evaluate the fitted ARIMA model.

The project examined:

* Standardised residuals
* ACF of residuals
* Normal Q-Q plot
* Ljung-Box test results

The Ljung-Box test results suggested that the residuals were largely uncorrelated. Although the normality assumption was not perfect, the residual diagnostics were considered acceptable for the project.

### 7. Forecasting

The selected ARIMA(5,1,1) model was used to forecast the next 10 monthly observations.

The forecast suggested a slight decline in fuel prices until around March 2024, followed by a gradual increase toward approximately 200 cents per litre.

## Key Findings

* Victoria fuel prices showed a clear long-term upward trend from 1999 to 2023.
* The original time series was non-stationary.
* Log transformation followed by first differencing helped stabilise the series.
* ACF and PACF analysis supported the use of ARIMA modelling.
* ARIMA(5,1,1) was selected as the final model after considering model fit and complexity.
* Residual diagnostics suggested the fitted model was broadly acceptable.
* The short-term forecast predicted a mild decline followed by a gradual increase.
* Fuel prices are highly sensitive to external shocks such as economic crises, pandemics, geopolitical events, and supply-demand changes.

## Project Files

| File                                               | Description                                                                                                                          |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `Victoria_Fuel_Price_Time_Series_ARIMA_Report.pdf` | Final statistical modelling report containing the full analysis, plots, ARIMA modelling, diagnostics, forecasts, and R code appendix |

## Tools and Technologies

* R
* Time series analysis
* ARIMA modelling
* ACF and PACF analysis
* KPSS stationarity test
* Residual diagnostics
* Ljung-Box test
* Data visualisation
* Forecasting

## R Packages Used

* `astsa`
* `tseries`

## Skills Demonstrated

* Statistical modelling
* Time series analysis
* Data transformation
* Stationarity testing
* ARIMA model selection
* Residual diagnostics
* Forecast interpretation
* R programming
* Statistical reporting
* Economic data analysis

## Limitations

The project recognises several limitations.

Fuel prices are highly volatile and affected by many unpredictable factors, including political events, economic conditions, environmental disruptions, supply chain changes, and sudden demand shocks.

ARIMA models rely heavily on historical patterns, so they may not fully capture sudden structural changes such as the COVID-19 pandemic or unexpected shifts in global energy markets. For this reason, the forecast should be interpreted as a short-term statistical estimate rather than a precise prediction of future fuel prices.

## Conclusion

This project demonstrates how time series methods can be used to analyse and forecast fuel price movements. By transforming the data, testing stationarity, fitting ARIMA models, and checking residual diagnostics, the analysis provides a structured approach to modelling monthly fuel prices in Victoria.

Although this is an undergraduate project, it shows important statistical modelling foundations and provides evidence of practical experience with time series forecasting, R programming, and applied data analysis.
