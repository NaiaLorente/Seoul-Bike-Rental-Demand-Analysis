# Seoul Bike Rental Demand Analysis

> **Team Acknowledgement**: This repository represents a collaborative group project. The data preprocessing, statistical testing, and visualizations were successfully designed and executed together as a team.

This project focuses on the time-series analysis of bike-sharing demand in Seoul, utilizing the `SeoulBikeData.csv` dataset. The primary goal is to analyze the stationarity and autocorrelation patterns of the rental data over time. 

---

## Dataset Overview

The analysis utilizes the Seoul Bike Data dataset, which is retrieved directly via a public Google Drive file ID. 

*   **Target Variable**: The primary variable analyzed is the `Rented Bike Count`.
*   **Features Included**: The dataset contains features such as Date, Hour, Temperature(°C), Humidity(%), Wind speed (m/s), Visibility (10m), Dew point temperature(°C), Solar Radiation (MJ/m2), Rainfall(mm), Snowfall (cm), Seasons, Holiday, and Functioning Day.

---

## Project Workflow

### 1. Data Loading and Preprocessing
*   The dataset is loaded into a Pandas DataFrame using `pydrive2` and Google Colab authentication credentials.
*   The `Date` and `Hour` columns are combined and converted into a single `Timestamp` index to facilitate time-series analysis.
*   The dataset is then sorted chronologically based on this new `Timestamp` index.

### 2. Stationarity and Random Walk Analysis
*   The target variable (`Rented Bike Count`) is tested for stationarity using the Augmented Dickey-Fuller (ADF) test from the `statsmodels` library.
*   The ADF test yields a statistic of -6.946970887975794 and a p-value of 9.9147820882503e-10.
*   Because the p-value is significantly less than 0.05, the time series is determined to be stationary rather than a non-stationary random walk.

### 3. Autocorrelation Analysis
*   An autocorrelation plot (ACF) is generated using `statsmodels.graphics.tsaplots`.
*   The plot uses 72 lags to visualize three full days of cyclical demand patterns in the bike rental counts.

---

## Technologies and Libraries Used

*   **Python 3**: Executed in a Google Colab GPU environment.
*   **Pandas**: For data loading, manipulation, and time-series indexing.
*   **Matplotlib**: For generating the autocorrelation visualizations.
*   **Statsmodels**: For conducting the Augmented Dickey-Fuller test and plotting the Autocorrelation function.
*   **PyDrive2 / oauth2client**: For secure Google Drive data extraction.