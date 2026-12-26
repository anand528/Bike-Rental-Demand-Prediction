# Bike Rental Demand Prediction Using Time-Series Analysis

## Project Overview

This project analyzes historical bike-sharing data and builds time-series forecasting models to predict daily bike rental demand. The original dataset contains hourly rental records and environmental/calendar information. The hourly rental counts are aggregated into daily totals for forecasting.

The project compares three forecasting approaches:

1. **ARIMA(1,1,1)** – models historical daily rental counts.
2. **SARIMA(1,1,1)(1,0,1,7)** – adds a weekly seasonal component.
3. **SARIMAX(1,1,1)(1,0,1,7)** – includes external environmental and calendar features.

## Project Objectives

- Understand and explore the bike rental dataset.
- Convert hourly rental records into daily rental observations.
- Analyze trends, weekday patterns, and time-series stationarity.
- Build and compare ARIMA, SARIMA, and SARIMAX models.
- Evaluate forecasts using MAE, MSE, and RMSE.
- Identify the best-performing model among the tested models.

## Dataset

The project uses the **Bike Sharing Dataset** (`hour.csv`), which contains hourly bike rental records and features such as:

- Date and hour
- Season and weekday
- Holiday and working-day indicators
- Weather situation
- Temperature, humidity, and windspeed
- Casual, registered, and total rental counts

The notebook aggregates the hourly `cnt` values into daily rental totals (`daily_cnt`).

### Add the dataset

1. Obtain the Bike Sharing Dataset from its original source.
2. Place `hour.csv` inside the `data/` folder.
3. The notebook loads it using:

```python
data = pd.read_csv('data/hour.csv')
```

The raw dataset is not included in this repository. Please check the dataset's original license and attribution requirements before redistributing it.

## Models and Evaluation

The notebook evaluates all models on the same chronological 80/20 train-test split.

| Model | MAE | RMSE |
|---|---:|---:|
| ARIMA(1,1,1) | 1514.71 | 2091.37 |
| SARIMA(1,1,1)(1,0,1,7) | 1515.60 | 2092.53 |
| SARIMAX(1,1,1)(1,0,1,7) | 1160.05 | 1403.37 |

**Best-performing model in this experiment:** SARIMAX, based on the lowest test MAE and RMSE among the three models evaluated.

Note: SARIMAX evaluation uses the observed external feature values from the test period. For operational future forecasting, corresponding future weather/calendar inputs must be available or forecast.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Repository Structure

```text
Bike_Rental_Demand_Prediction_GitHub/
├── Bike_Rental_Demand_Prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## Installation and Usage

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. (Recommended) Create and activate a virtual environment.
4. Install the dependencies:

```bash
pip install -r requirements.txt
```

5. Place `hour.csv` inside the `data/` folder.
6. Start Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `Bike_Rental_Demand_Prediction.ipynb` and run the cells from top to bottom.

## Limitations and Future Improvements

- The dataset covers two years, so longer-term patterns should be validated with additional data.
- Categorical variables may be better represented using appropriate encoding rather than treating category codes as continuous numeric values.
- The SARIMAX test evaluation uses actual test-period external features; real future forecasts require future feature values.
- Further model configurations and forecasting approaches can be evaluated.

## Author

**Anand Kumar Chelli**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning
