# Monthly Superstore sales forecasting

How well could a planner in February 2018 have forecast the next ten months of sales? In this backtest, **Prophet recorded 15.34% MAPE**, the lowest error of the four approaches. Its RMSE was **72.0% below** the last-value baseline.

[Forecasting notebook](notebooks/Kaggle%20Superstore%20Sales%20Forecasting.ipynb) · [Source order lines](data/Kaggle%20Superstore%20Sales%20Forecasting.csv)

## One forecast origin for all four models

The analysis sums 9,800 order lines into 48 monthly sales totals.

The 11 rows with missing postal codes still contain a sales value and order date. Including them keeps total modeled revenue equal to the source.

- **Training** covers January 2015 through February 2018, a total of 38 months.

- **Evaluation** covers March through December 2018, a total of 10 months.

- **Forecast inputs** contain no sales from the evaluation period. For the random forest, the first six months supply history for 32 training examples. Each later forecast uses earlier predictions to update the lags and rolling means.

| Forecast | Months evaluated | RMSE | MAPE |
|---|---:|---:|---:|
| Last observed monthly sales | 10 | 51,845.36 | 65.74% |
| ARIMA(1,0,1) | 10 | 33,956.32 | 32.09% |
| Recursive random forest | 10 | 28,339.75 | 31.16% |
| Prophet | 10 | 14,511.73 | 15.34% |

The notebook computes this table from model predictions.

One holdout period cannot establish how rankings would change at different forecast dates. Rolling backtests and a seasonal baseline would help answer that question.

## Reproduce the backtest

Use Python 3.12 in a virtual environment from the repository root.

```bash
python -m pip install -r requirements.txt
jupyter notebook "notebooks/Kaggle Superstore Sales Forecasting.ipynb"
```

Run the notebook from the beginning. It checks source totals, chronological order, the size of the training matrix and the forecast horizon. Numerical results may vary slightly across platforms.
