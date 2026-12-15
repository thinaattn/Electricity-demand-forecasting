# Electricity Demand Forecasting in Cambodia Using Time Series Analysis

**Research Proposal**

## 1. Problem and Intended User

Electricity demand in Cambodia has increased over time as the country's population, economy, and industrial activities have developed. Understanding how demand has changed can provide useful background for people involved in electricity supply, infrastructure, and energy planning.

This project will examine Cambodia's historical annual electricity demand and use time series analysis to forecast future demand. It will also explore how demand has changed alongside selected economic, demographic, and temperature indicators. The main focus, however, is the analysis and forecasting of the electricity-demand time series.

## 2. Target and Unit

The main forecasting target is **annual electricity demand in Cambodia**, measured in **terawatt-hours (TWh)**.

The target will be taken from the `Demand` category in the Ember yearly electricity dataset. In the downloaded Ember file, the numerical measure is stored in the `Generation (TWh)` column; for rows where `Electricity source` is `Demand`, this column contains the demand values. The group will keep this distinction clear and will not treat total generation as demand.

GDP, total population, urban population, industrial value added, and temperature will be considered as supporting variables for historical comparison. They will not automatically be included as predictors in the final forecasting model.

## 3. Frequency and Time Index

The main target series uses **annual observations**, indexed by calendar year.

The uploaded Ember dataset contains Cambodia's `Demand` observations from 2000 to 2025, giving 26 annual values. World Bank indicators will be aligned to the same annual index where data are available.

NASA POWER temperature data are supplied as monthly values for multiple regional grid locations. These data will be processed separately to create suitable annual temperature summaries. The group will document the spatial filtering and aggregation method before describing the result as a Cambodia-wide temperature estimate.

## 4. Forecast Horizon

The initial forecasting task is **one year ahead**, using the latest available historical demand observations.

The final forecast origin and evaluation periods will be confirmed after checking the dataset and the lecturer's requirements. The group will preserve the chronological order of the observations. Data will not be randomly shuffled, and the final test period will be kept separate from model selection and tuning.

## 5. Data Sources and Suitability

The project uses three secondary data sources:

| Data source | Information used | Role in the project |
|---|---|---|
| Ember Yearly Electricity Data | Cambodia annual electricity demand and generation measures | Primary forecasting target and electricity-sector context |
| World Bank World Development Indicators | GDP, population, urban population, industrial value added, and electricity access | Supporting variables for historical comparison |
| NASA POWER | Monthly temperature at 2 meters (T2M) | Supporting climate context; aggregated to annual features if appropriate |

The Ember file is a global yearly dataset. The group filters it to `Area = Cambodia` and selects `Electricity source = Demand` for the target series. `Total generation` is a separate supply-side measure and will not be used as a substitute for demand.

The World Bank file contains Cambodia's World Development Indicators in a wide format, with years in separate columns. Candidate indicators include GDP (constant 2015 US$), total population, urban population, and industry (including construction) value added (% of GDP). The access-to-electricity indicator has a shorter observed period in the downloaded file, so the group will check coverage before using it.

The NASA POWER file contains T2M values for 81 regional grid locations from 2000 to 2025. The downloaded regional bounding box is approximate and includes grid locations that may fall outside Cambodia. Therefore, the group will not simply average all grid locations and label the result as a national Cambodian average. Grid locations will first be checked against Cambodia's boundary; the spatial aggregation method and any limitations will be documented.

The Ember demand series has 26 annual observations. This is a small sample, so the project will prioritize simple forecasting methods and a limited number of justified supporting variables. Missing values, unusual observations, units, data definitions, and source coverage will be checked before modelling. No missing observations will be silently removed or replaced with invented values.

## 6. Initial Time-Series Exploration

The initial exploration will focus first on the historical electricity-demand series. The group plans to:

- Plot annual electricity demand with clearly labelled axes and units.
- Describe the long-term trend and identify unusually large or small year-to-year changes.
- Calculate annual absolute and percentage changes in demand.
- Examine whether the series appears stationary and use an appropriate stationarity test as supporting evidence.
- Inspect autocorrelation using ACF and PACF plots, while interpreting them cautiously because the series is short.
- Consider differencing if the series shows non-stationary behaviour.
- Check missing years, duplicate years, invalid values, and consistency of the annual time index.
- Compare demand with selected World Bank and annual temperature indicators using plots and descriptive or correlation analysis.

These supporting comparisons can show how the indicators move alongside electricity demand, but they cannot establish that one variable causes demand to change. Because the target is annual, the project will not attempt to identify monthly or daily seasonality.

## 7. Tentative Forecasting Models and Methods

The main task is to forecast future annual electricity demand. The group will begin with simple methods and select models based on the observed pattern and chronological validation.

### 7.1 Naive Forecasting (Baseline)

The Naive method uses the most recently observed demand value as the forecast for the next year. It will provide a simple baseline against which the other methods can be compared.

### 7.2 Exponential Smoothing

An Exponential Smoothing method will be considered if it is suitable for the pattern in the demand series. The specific form will depend on whether the historical series shows a level only or a trend. The group will avoid adding seasonal components because the target data are annual.

### 7.3 ARIMA

ARIMA may be considered after examining the time-series plot, stationarity, differencing requirements, and ACF/PACF. Model parameters will be kept simple because only 26 annual observations are available.

### 7.4 Model Evaluation

Forecasting approaches will be compared using chronological validation. Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE) will be reported; additional metrics may be included if they are appropriate for the data. The group will document the forecast origins, training periods, validation procedure, and model settings.

The final test period will be reserved and will not be used to select models, tune parameters, or decide preprocessing rules. Model complexity will be limited to reduce overfitting.

### 7.5 Supporting Indicator Analysis

GDP, population, urban population, industrial value added, and temperature may be examined through time plots, scatter plots, and correlation analysis. This supporting work will help describe the historical context of electricity demand. A multivariate forecasting model will only be considered if suitable predictor values would genuinely be available at the forecast date and the limited sample can support a fair evaluation. Otherwise, these variables will remain part of the historical exploratory analysis rather than being used to claim an operational future forecast.

## 8. Decision Use and Limitations

The forecast may provide an indication of possible changes in Cambodia's annual electricity demand and serve as background information for discussions about electricity supply and infrastructure planning. It is not intended to replace official energy forecasts or operational planning systems.

The project has several limitations. First, the target series contains only 26 annual observations, which restricts model complexity and the amount of data available for validation. Second, some supporting indicators may have shorter coverage than the demand series. Third, annual observations cannot describe short-term or seasonal demand changes. Finally, relationships between demand and supporting indicators do not establish causation.

The group will use simple models, chronological evaluation, careful data checks, and cautious interpretation. Forecasts will be presented as estimates with limitations, not as guaranteed future demand.

## 9. Questions to Answer Before Finalizing the Dataset

- Does the Ember `Demand` category provide a consistent annual target for Cambodia?
- Are all years from 2000 to 2025 present, with no duplicate year records?
- Are the latest Ember observations historical values or estimates, according to the source methodology?
- Which World Bank indicators have enough overlapping annual coverage to be useful?
- Have the NASA POWER grid locations been checked against Cambodia's geographic boundary?
- How will monthly temperature values be summarized into annual features?
- How many observations will remain in each analysis after alignment?
- Is the available history sufficient for a simple model and a defensible chronological evaluation?
- Which years will be used for training, validation, and the final test period?
- Are source attribution and licence requirements documented?

## 10. Expected Outcomes

The project is expected to produce:

- A documented annual electricity-demand time series for Cambodia.
- An exploratory description of historical demand trends and year-to-year changes.
- An examination of stationarity and autocorrelation as part of the time-series analysis.
- A comparison of Naive, suitable Exponential Smoothing, and ARIMA forecasting approaches.
- Forecast estimates for the selected one-year-ahead horizon, evaluated chronologically.
- Supporting visual and statistical comparisons with selected economic, demographic, and temperature indicators.
- A reproducible analysis notebook and clear documentation of data sources and processing decisions.

## 11. Tools and Technologies

- **Python:** Main programming language.
- **Pandas and NumPy:** Data loading, integration, cleaning, and preprocessing.
- **Matplotlib and Seaborn:** Time-series plots and exploratory visualizations.
- **Statsmodels:** Exponential Smoothing, ARIMA, and supporting time-series analysis.
- **Jupyter Notebook:** Reproducible analysis and documentation.
- **Visual Studio Code:** Development environment.

## 12. Project Timeline

| Phase | Planned activities |
|---|---|
| Phase 1 | Confirm data sources, download datasets, and document provenance |
| Phase 2 | Filter, align, clean, and inspect annual data |
| Phase 3 | Conduct time-series exploration, including trend, stationarity, and autocorrelation checks |
| Phase 4 | Establish chronological validation and implement the Naive baseline |
| Phase 5 | Develop and compare suitable Exponential Smoothing and ARIMA models |
| Phase 6 | Interpret results, document limitations, and prepare the final portfolio |

## 13. Conclusion

This project will examine and forecast Cambodia's annual electricity demand using historical time-series data. It will begin by exploring the demand series, including its trend, stationarity, and autocorrelation, before comparing simple forecasting approaches. Economic, demographic, and temperature indicators will provide supporting historical context rather than distract from the main forecasting task. Given the limited number of annual observations, the group will select methods carefully and evaluate them in chronological order. The aim is to produce a clear, reproducible, and appropriately cautious analysis of what the historical data can tell us about future electricity demand.
