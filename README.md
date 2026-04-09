# Time Series Analysis of Livestock Data: Box-Cox Transformation, ARIMA Modelling, and Forecasting

## Overview

This lab report is submitted for **MH4500 Time Series Analysis** (Lab 3). It walks through a complete time series modelling pipeline applied to a univariate livestock dataset (`cow.dat`), covering exploratory analysis, variance-stabilising transformation, stationarity testing, ARIMA model identification and selection, and multi-step ahead forecasting.

## Dataset

The dataset (`cow.dat`) consists of **75 observations** of a univariate time series. The raw series exhibits non-constant variance (heteroscedasticity) — fluctuations are visibly larger in the early observations and diminish over time — and a slowly decaying ACF, both of which indicate non-stationarity in both variance and mean.

## Methodology

### 1. Exploratory Data Analysis
The raw time series and its ACF are plotted to assess stationarity visually before any transformations are applied.

### 2. Box-Cox Transformation
A Box-Cox transformation is applied to stabilise the variance. The optimal lambda is selected using Guerrero's (1993) method via the `BoxCox.lambda` function from the `forecast` package.

### 3. Differencing
The number of differences required for mean-stationarity is determined using `ndiffs`. One round of first-order differencing is applied to the Box-Cox transformed series.

### 4. ARIMA Model Identification
ACF and PACF plots of the differenced, transformed series are examined to identify candidate models:
- **ARIMA(0,1,5)** — suggested by the ACF (MA(5) structure)
- **ARIMA(6,1,0)** — suggested by the PACF (AR(6) structure)
- **ARIMA(6,1,5)** — a combined ARMA candidate

A significance test on the mean of the differenced series confirms that no drift term is needed (`include.mean = FALSE`).

### 5. Diagnostic Checking & Model Selection
Residual diagnostics (`tsdiag`) are performed for all three candidate models. AIC values are compared and **ARIMA(0,1,5)** is selected as the best model, having the lowest AIC while maintaining white-noise residuals and non-significant Ljung-Box statistics.

### 6. Forecasting
The selected ARIMA(0,1,5) model is used to produce a **6-step ahead forecast** on the Box-Cox transformed scale, with 95% confidence intervals.

## Key Results

| Model | AIC | Residual Diagnostics |
|---|---|---|
| ARIMA(0,1,5) | Lowest | Pass (Ljung-Box p > 0.05) |
| ARIMA(6,1,0) | Higher | Pass |
| ARIMA(6,1,5) | Higher | Pass |

The **ARIMA(0,1,5)** model is selected as the final model.

## Dependencies

This project is written in **R** using an R Markdown (`.Rmd`) document. The following package is required:

```r
install.packages("forecast")
```

## How to Run

1. Clone or download the repository.
2. Open `MH4500 Lab Questions 3.Rmd` in **RStudio**.
3. Set the working directory to the project folder (or update the `setwd()` path in the first chunk).
4. Click **Knit** to render the report as a PDF.

## File Structure

```
MH4500 Lab 3/
├── cow.dat                        # Raw time series dataset (75 observations)
├── MH4500 Lab Questions 3.Rmd     # R Markdown source file
├── MH4500-Lab-Questions-3.pdf     # Compiled lab report (PDF output)
├── R for ARIMA.pdf                # Reference material on ARIMA modelling in R
└── README.md                      # This file
```

## Author

**Choo Yi Ken**  
MH4500 Time Series Analysis, March 2026
