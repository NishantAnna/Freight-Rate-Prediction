# Freight Rate Prediction Challenge

## Project Overview
This project develops a machine learning regression model to predict freight rates using historical load information.

## Model
The final model uses HistGradientBoostingRegressor with:
- Median imputation for numerical features
- Most-frequent imputation for categorical features
- One-hot encoding for equipment
- Engineered distance and weight features

## Validation Strategy
Chronological validation was used:

| Split | Training Period | Validation Period |
|---|---|---|
| 1 | January–June 2025 | July–August 2025 |
| 2 | January–August 2025 | September–October 2025 |

Final average validation MAE: **129.078**

## Project Files
- `eda.ipynb`: Exploratory data analysis
- `cleaning.ipynb`: Data cleaning experiments
- `preprocessing.ipynb`: Preprocessing workflow
- `model.ipynb`: Model development and prediction
- `date_feature_experiment_results.csv`: Date feature experiment results
- `freight_rate_model.pkl`: Saved model
- `validation_predictions.csv`: Validation predictions
- `score.py`: Assessment scoring script (include only if permitted)
- `requirements.txt`: Python dependencies
- `Freight_Rate_Prediction_Report_Final.pdf`: Assessment report

## Installation

```bash
python -m pip install -r requirements.txt
```

## Run the Scoring Script

```bash
python score.py --predictions validation_predictions.csv --december-predictions data/december_chart_inputs.csv
```

## Evaluation Metric
Mean Absolute Error (MAE) was used for chronological model validation.
