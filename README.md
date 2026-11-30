# NYC Emergency Medical Services Demand and Response-Time Forecasting

**ADS-506: Applied Time-Series Analysis · University of San Diego · Fall 2026**  
**Project team:** Christopher Andra, Daniel Lopez, and Danitza Loya

## Business Question and Purpose

**How can NYC EMS use historical data to forecast future emergency incident demand and EMS response times?**

The objective is to forecast weekly incident counts and average **call-to-arrival time** for life-threatening and non-life-threatening EMS incidents. These estimates may help leadership anticipate workload and recognize potential response-time pressures when discussing staffing, coverage, and operational readiness. This is a forecasting project, **not** a causal study of delays or an optimization model that determines exact staffing levels.

## Interactive Shiny Application

**[Explore the live NYC EMS forecasting app](https://01a206d9-e053-629e-cd8f-364c84d72eb5.share.connect.posit.cloud/)**

This companion Shiny application provides an interactive way to explore the NYC EMS forecasting project. The app may use model settings or results that differ from the detailed analysis below. Availability depends on the Posit deployment and its sharing settings.

## Data

- **Source:** [NYC Open Data — 911 End-to-End Data](https://data.cityofnewyork.us/Public-Safety/911-End-to-End-Data/t7p9-n9dy)
- **Scope:** NYC emergency medical services (EMS) records, aggregated to regular weekly observations.
- **Historical period:** November 18, 2013–September 14, 2026 (**670 weeks**).
- **Categories:** Life-Threatening and Non-Life-Threatening.
- **Primary fields:** `Week`, `Category`, `Incidents`, `Arrival_Seconds`, `Dispatch_Minutes`, `Travel_Minutes`, and `Total_Incidents`.
- **Train/test split:** First **618 weeks** for training (through September 15, 2025), followed by a **52-week holdout** (September 22, 2025–September 14, 2026).

**Important demand definition:** The *classified total* forecast is built from the two classified categories. The source's overall `Total_Incidents` includes 23 incidents without those classifications, so it is not identical to classified demand. Independently fitted total and category forecasts are also **not mathematically reconciled** and need not sum exactly.

## Repository Organization

The project contains five numbered Quarto analyses that work together. **File 03 is the original demand forecasting analysis; File 04 expands that work rather than replacing it.**

| Analysis file | Purpose |
|---|---|
| `code/01_data_cleaning_EDA.qmd` | Clean and examine the EMS data, visualize trends and patterns, and prepare the weekly series. |
| `code/02_*` | Prepare the chronological training and testing datasets. |
| `code/03_*` | Develop and evaluate initial EMS incident-demand forecasts, including ARIMA and ETS comparisons. |
| `code/04_transformation_cv_followup.qmd` | Extend demand forecasting with additional model tuning, rolling-origin cross-validation, multi-horizon checks, and updated projections. |
| `code/05_response_time_forecasting.qmd` | Analyze and forecast call-to-arrival response times, including model validation. |

The entries with `*` are filename patterns, since the exact filenames for Files 02 and 03 should be confirmed against the repository. The results for Files 03 and 04 use different evaluation procedures; their error measures should not be treated as directly interchangeable.

Supporting project folders include `data/raw/` for source data and `data/processed/` for cleaned weekly series and modeling inputs.

## Analysis Workflow

1. **Data preparation and exploration:** Clean and organize weekly EMS observations; visualize incident volumes and call-to-arrival times; examine trends, seasonality, unusual periods, and decomposition.
2. **Initial forecasting:** Evaluate ARIMA and exponential smoothing (ETS) models, including forecast errors and residual diagnostics; preserve the original 52-week holdout evaluation as a distinct analysis.
3. **Expanded model search:** Systematically evaluate **9 ARIMA configurations** (`p = 0, 1, 2`; `d = 1`; `q = 0, 1, 2`) and **7 ETS configurations** (six specified structures plus automatic ETS), using training-period rolling-origin validation.
4. **One-week-ahead cross-validation:** Use `stretch_tsibble(.init = 260, .step = 13)` and compare **RMSE**, **MAE**, and **MAPE**.
5. **Multi-horizon validation:** Shortlist four candidate models for each analysis and evaluate forecasts at **1, 4, 12, and 52 weeks**; use `stretch_tsibble(.init = 260, .step = 26)`, retain complete 52-week validation windows, and select using RMSE pooled across those windows. All model-selection windows use the training period, not the original holdout.
6. **Final projections:** Refit selected models on all available historical data through September 14, 2026 and produce up to 52 weeks of forecasts with uncertainty intervals.

**Interpretation note:** A one-week-ahead winner may not remain the best model across a full 52-week horizon. Cross-validation errors reported below are **not** the same as independent holdout test errors. A full-data refit is used only after the model-selection procedure.

## Forecast Results: Weekly Incident Demand

The multi-horizon validation selected the following models for the three demand targets:

| Forecast target | Selected model | Pooled 52-week CV RMSE | CV MAPE | First forecast week: Sep 21, 2026 |
|---|---|---:|---:|---:|
| Total classified incidents | ARIMA(0,1,0) | 2,082.85 incidents | 7.15% | ~21,962 incidents |
| Life-threatening incidents | Automatically selected ETS | 989.70 incidents | 7.16% | ~10,630 incidents |
| Non-life-threatening incidents | ARIMA(0,1,0) | 1,404.21 incidents | 8.85% | ~11,300 incidents |

The overall demand projections are broadly stable over the forecast horizon; longer-horizon uncertainty increases. The total classified forecast is fitted separately from the two category forecasts, so the displayed estimates do not add up exactly.

**Demand forecasting analyses:** `code/03_*` contains the initial models and original holdout comparisons; `code/04_transformation_cv_followup.qmd` contains the expanded validation and forecast results shown in the table above.

## Forecast Results: EMS Response Times

Response time refers to **average time from the 911 call until an EMS unit arrives**, not just driving or travel time.

| EMS category | Selected model | Pooled 52-week CV RMSE | CV MAPE | First forecast week: Sep 21, 2026 |
|---|---|---:|---:|---:|
| Life-threatening | ARIMA(1,1,1) | 48.77 seconds | 4.97% | ~15.18 minutes |
| Non-life-threatening | ETS(A,N,N) | 190.62 seconds | 12.47% | ~40.63 minutes |

The life-threatening estimate decreases modestly over the first few weeks before stabilizing; the non-life-threatening point forecast remains approximately flat. Both models show increasing uncertainty at longer horizons. These are forecasts **relative to the September 2026 data cutoff**, not statements that those calendar dates are still in the future.

**Response-time forecasting analysis:** `code/05_response_time_forecasting.qmd`.

## Historical Planning Insight

The historical data show rising non-life-threatening call-to-arrival times despite incident volume not rising at the same rate. An illustrative comparison:

| Week beginning | Non-life-threatening incidents | Average call-to-arrival time |
|---|---:|---:|
| January 12, 2026 | 11,551 | 19.81 minutes |
| June 29, 2026 | 11,517 | 43.75 minutes |

These weeks had just **34 incidents** difference, yet average call-to-arrival time was approximately **24 minutes longer** in June. This illustrates why volume and arrival time should be examined separately. It **does not establish what caused the difference**. Available dispatch and travel measures can help describe where elapsed time accumulated, but confirming causes or staffing needs would require additional operational evidence.

## Reproducing the Analysis

This project uses **R**, **Quarto**, and the **fpp3 / tidyverts** forecasting ecosystem. Open the repository in RStudio or Posit, install the packages referenced in the `.qmd` files, and confirm the raw and processed data paths. Work through Files **01–05 in order**, since the later analyses build on data preparation and earlier forecasting work.

For example, from the repository root, the expanded demand and response-time reports can be rendered as:

```bash
quarto render code/04_transformation_cv_followup.qmd
quarto render code/05_response_time_forecasting.qmd
```

Render Files 01–03 using their actual repository filenames first, and check relative paths if rendering from a different working directory. The larger cross-validation searches can take additional computation time.

## How the Additional Validation Builds on the Initial Models

- Expanded ARIMA and ETS configuration searches for demand and response-time forecasting.
- Added one-week-ahead rolling-origin comparisons and longer 1-, 4-, 12-, and 52-week forecast checks.
- Selected distinct models for different incident and response-time series based on longer-horizon cross-validation.
- Refit the selected models using the complete historical dataset and updated their forecasts.
- Clarified the **business objective**, forecast interpretation, and important limits on causal conclusions.

## Limitations and Next Steps

- Forecasts are estimates with uncertainty, especially further into the future.
- Operational shocks and changing EMS practices may reduce accuracy.
- The model comparison does not identify root causes of response delays or prescribe exact ambulance/staff counts.
- Category forecasts are independent of the total and are not reconciled.
- Potential future work: analyze dispatch and travel components in greater depth; incorporate staffing, unit availability, geographic, traffic, and hospital-turnaround data; periodically update and revalidate forecasts.

## Attribution

- **Data:** [NYC Open Data, 911 End-to-End Data](https://data.cityofnewyork.us/Public-Safety/911-End-to-End-Data/t7p9-n9dy).
- **Course:** ADS-506, Applied Time-Series Analysis, University of San Diego (Fall 2026).
- **Team:** Christopher Andra (data preparation/exploration and additional validation), Daniel Lopez (demand forecasting), Danitza Loya (response-time forecasting). The expanded model tuning and validation results in this README reflect the updated analysis. Review the final code and published report together to ensure the same results are represented.

## AI-Assisted Development

ChatGPT and OpenAI Codex assisted with portions of code development, troubleshooting, visualization, and documentation. The team is responsible for reviewing the data, methods, calculations, and interpretations and following course requirements for disclosure.
