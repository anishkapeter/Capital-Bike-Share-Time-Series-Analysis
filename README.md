## Capital Bike Share Time Series Forecasting

### Objective
Analyze and forecast Capital Bike Share usage over time to support operational and capacity planning decisions.

### Business Context
Bike-sharing companies rely on accurate demand forecasts to:
- Allocate bikes efficiently across stations
- Plan maintenance and rebalancing schedules
- Anticipate short-term spikes and long-term usage trends

In this project, daily bike share usage data from New York City was analyzed to understand temporal patterns and compare multiple forecasting approaches.

### Data
- Multivariate time series bike share data recorded over time
- Response variable: Bike share demand
- Explanatory variables: Time-dependent factors influencing usage (e.g., trends, seasonality, covariates)

### Methods & Models
Four modeling approaches were implemented and compared:

1. **Univariate Time Series Models**
   - ARMA / ARIMA / Signal-plus-noise models
   - Model identification using ACFs, PACFs, and spectral density plots

2. **Multivariate Time Series**
   - Vector Autoregression (VAR) with at least one explanatory variable
   - Examined dynamic relationships between demand and covariates

3. **Neural Network Model**
   - Multilayer perceptron (MLP) for nonlinear time series forecasting

4. **Ensemble Model**
   - Combined forecasts from multiple models to assess ensemble performance

### Model Evaluation
Models were evaluated using:
- Average Squared Error (ASE)
- Rolling window RMSE
- Short-term and long-term forecast horizons chosen based on operational planning needs

Performance comparisons focused on interpretability and forecast stability, not only lowest error metrics.

### Forecasting
- Generated point forecasts and prediction intervals (where applicable)
- Compared short-term vs. long-term forecast behavior across models
- Assessed trade-offs between classical statistical models and machine learning approaches

### Tools & Technologies
- R
- Time series packages (`astsa`, VAR modeling tools)
- Forecast diagnostics (ACF, spectral analysis)
- Neural networks (MLP)
- R Markdown 
- PowerPoint for presentation

### Files
- Analysis notebook / R Markdown: Full modeling workflow
- Presentation slides: Summary of methods and results
- Forecast visualizations and diagnostics

### Key Takeaways
- Classical time series models provided strong interpretability and stable long-term forecasts
- Neural networks captured nonlinear patterns but required careful tuning
- Ensemble forecasting offered robustness across forecast horizons
- Model selection should balance accuracy, interpretability, and business context
