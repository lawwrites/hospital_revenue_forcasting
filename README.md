# Hospital Revenue Forecasting Using ARIMA Time Series Modeling

---

# Executive Summary

This whitepaper presents a time series analysis of hospital revenue over a two-year period (731 days). The objective was to determine how revenue evolved over time and whether future performance could be forecasted using statistical modeling techniques.

An ARIMA (Autoregressive Integrated Moving Average) model was implemented to capture trend behavior and forecast future revenue. After evaluating stationarity, autocorrelation, and model diagnostics, the optimal configuration was identified as:

**ARIMA (1, 1, 0)**

The model successfully removed trend components through first-order differencing and produced stable forecasts with reliable prediction intervals up to one year. Beyond that horizon, forecast uncertainty increases substantially.

Findings indicate revenue growth followed by stabilization, with notable volatility between days 250 and 475.

---

# 1. Organizational Context

Healthcare institutions depend on revenue forecasting for:

* Budget planning
* Capital investment decisions
* Staffing allocation
* Technology investment
* Cost containment strategy

Understanding revenue trajectory over time enables leadership to distinguish between sustained growth and temporary fluctuations.

This study addresses the strategic question:

**How has hospital revenue changed over the last two years, and what can we reasonably forecast moving forward?**

---

# 2. Methodology

## 2.1 Data Structure

* Observations: 731 daily revenue values
* Time index: Day
* No missing values
* Evenly spaced intervals
* No duplicates

Day was treated as the time index to preserve temporal order.

---

## 2.2 Stationarity Assessment

Initial visualization revealed an upward trend followed by a sideways pattern.

The Augmented Dickey-Fuller (ADF) test confirmed non-stationarity:

* ADF Statistic: -2.21
* p-value: 0.19 (> 0.05)

Conclusion: Fail to reject null hypothesis → data is non-stationary.

To correct this, first-order differencing (d = 1) was applied.

---

## 2.3 Model Selection

A grid search tested combinations of:

* p ∈ {0,1,2}
* d ∈ {0,1}
* q ∈ {0,1}

Selection metric: Akaike Information Criterion (AIC)

Optimal model:

**ARIMA (1, 1, 0)**
AIC: 582.55

This indicates:

* One autoregressive component
* First-order differencing
* No moving average component

Seasonality testing via spectral density and STL decomposition indicated no persistent seasonal cycles, confirming ARIMA was appropriate over SARIMA.

---

## 2.4 Train/Test Split

To preserve chronological integrity:

* 67% training set
* 33% testing set
* No shuffling

This ensured model training only used past data to predict future values.

---

# 3. Model Performance

Test set evaluation:

* Mean Absolute Error (MAE): 4.61
* Mean Squared Error (MSE): 28.22

Interpretation:

On average, revenue predictions deviate by approximately 4.6 units. Larger deviations are penalized more heavily under MSE.

Residual diagnostics showed:

* Residuals fluctuate randomly around zero
* No visible autocorrelation
* ACF values remain within 95% confidence bands

Conclusion: The model successfully captured predictable structure, leaving white noise residuals.

---

# 4. Forecast Analysis

Using ARIMA (1,1,0), a 365-day forward forecast was generated.

Key observations:

* Forecast stabilizes into a flat trajectory
* No projected seasonal oscillation
* Confidence intervals widen progressively
* Reliability declines after approximately 300 days

This indicates:

Revenue is likely to remain stable in the near term, but forecast uncertainty increases significantly beyond one year.

---

# 5. Operational Interpretation

Historical revenue behavior:

* Strong upward trend through ~Day 250
* Volatility between Days 250–475
* Dip near Day 550
* Transition into sideways stabilization

The optimized ARIMA model captures this stabilization phase rather than projecting continued aggressive growth.

The widening confidence cone suggests increasing forecast risk over longer horizons.

---

# 6. Strategic Recommendations

Based on findings:

1. Limit forecast planning horizon to 12 months.
2. Retrain model quarterly to maintain predictive stability.
3. Conduct operational review of revenue volatility between Days 250–475.
4. Investigate revenue dip near Day 550 to identify causal drivers.
5. Consider external economic or policy variables in future model iterations.

---

# 7. Limitations

* Model assumes linear and additive structure
* No exogenous predictors included
* No macroeconomic variables incorporated
* Forecast confidence decreases over long horizons

Future iterations may explore:

* ARIMAX with external regressors
* Rolling-window retraining
* Structural break testing
* Scenario-based forecasting

---

# 8. Conclusion

The ARIMA (1,1,0) model provides a statistically sound framework for short- to medium-term hospital revenue forecasting.

Revenue growth over the two-year period transitioned into stabilization. The model captures this shift effectively and provides reliable forecasts up to one year.

For executive planning, this model offers a practical forecasting tool when maintained and periodically retrained.
