# Yield Prediction: Classical + ML Time-Series Modeling

This repository contains a crop-yield forecasting workflow with two complementary approaches:

- Classical time-series modeling (SARIMAX) for interpretable temporal structure.
- Machine-learning time-series pipelines (XGBoost, Random Forest, ensemble variants) with lag and rolling features.

The work focuses especially on wheat monthly data segmented by soil type, and compares model behavior on the same time-based evaluation setup.

## What We Built

The notebooks implement a full forecasting pipeline:

1. Data preparation
- Load monthly wheat data from `data/wheat_monthly_soiltype.csv`.
- Convert `Year_Month` to a proper monthly time index.
- Keep soil-type context for grouped feature engineering.

2. Time-series feature engineering
- Multi-horizon lag features (including 1, 2, 3, 4, 6, 12, 24-month windows).
- Rolling statistics (mean, std, min, max, median, range).
- EWMA features for short/long memory effects.
- Growth and difference-based temporal signals.

3. Classical model track
- SARIMAX-based forecasting setup using the monthly indexed series.
- Residual and time-series diagnostics support (ADF, ACF/PACF, Ljung-Box imports and usage patterns in notebooks).
- Serves as an interpretable baseline.

4. ML time-series track
- Time-aware model training using engineered features.
- Main models include XGBoost and Random Forest, plus blended/ensemble predictions in the ML notebook.
- Uses temporal validation strategy (`TimeSeriesSplit`) instead of random CV.

5. Hyperparameter optimization
- Grid-style search and Optuna-based tuning are both included in the notebook workflow.
- Tuned models are re-evaluated on holdout periods.

6. Comparison and evaluation
- Side-by-side performance comparisons between classical and ML pipelines.
- Uses standard regression metrics (MAE, RMSE/MSE, MAPE, R2) and visual result checks.
- Includes overall and soil-type-level result views.

## Repository Layout

```text
yield_prediction/
|-- crop_yield_dataset.csv
|-- crop_data_wheat.csv
|-- crop_data_*.csv
|-- wheat_preprocessed.csv
|-- data/
|   |-- wheat_monthly_soiltype.csv
|   |-- wheat_full_preprocessed.csv
|   |-- wheat_train_data.csv
|   |-- wheat_test_data.csv
|   |-- X_train.csv
|   |-- X_test.csv
|   |-- y_train.csv
|   `-- y_test.csv
|-- notebooks/
|   |-- basic.ipynb
|   `-- ML.ipynb
|-- models/
`-- README.md
```

## How To Run

1. Open this folder in VS Code.
2. Create/activate your Python environment.
3. Install required packages (typical set used by notebooks):
   - pandas, numpy
   - matplotlib, seaborn
   - scikit-learn
   - statsmodels
   - xgboost
   - optuna
   - joblib
   - jupyter/ipykernel
4. Start Jupyter and run:
   - `notebooks/basic.ipynb` for baseline exploration and preparation flow.
   - `notebooks/ML.ipynb` for the full ML + classical comparison pipeline.

## Why This Structure Matters

- Classical models provide interpretability and a robust baseline for temporal behavior.
- ML pipelines capture nonlinear patterns and interactions among weather/soil signals.
- Using both gives better confidence: you can validate that gains are real, not just model complexity.

## Current Scope

- Main demonstrated workflow: wheat monthly yield by soil type.
- Data files for multiple crops are included, so the same pipeline can be extended crop-by-crop.

## Results Template (Fill After Next Run)

Use this quick template to record your latest evaluation metrics.

```text
Run Date: YYYY-MM-DD
Dataset Split: train = <period>, test = <period>

Model Comparison (Overall Test Set)
| Model               | MAE    | RMSE   | R2     |
|---------------------|--------|--------|--------|
| SARIMAX             |        |        |        |
| XGBoost             |        |        |        |
| Random Forest       |        |        |        |
| Ensemble (if used)  |        |        |        |

Best Model: <name>
Notes: <key observations>
```
