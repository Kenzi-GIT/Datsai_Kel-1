# Stock Return Prediction — Datsai Kel-1

JPX Tokyo Stock Exchange return modeling. A group project on EDA, chronological validation, feature engineering, and outlier handling, with a baseline reproduction kept separate.

## What is in this repository

- `EDA&Preprocessing/Main_Notebook.ipynb` — loads the JPX panel, splits by date, cleans missing OHLC rows, builds temporal, return, volatility, and volume features, caps outliers, and prepares scaling for SVR and LSTM.
- `Baseline/assignment3_baseline.ipynb` — replicates the assigned paper pipeline with SVR (RBF) and LSTM. Global scaling before the split is kept deliberately, per assignment instructions, to match the paper's methodology. The notebook documents this as leakage and not as recommended practice.
- Raw CSV files (`stock_prices.csv`, `train.csv`, `test.csv`) are gitignored and not included.
- Exploration and modeling experiments live on the other branches. `main` holds the EDA/preprocessing notebook and the baseline reproduction.

## Data and split

JPX Tokyo Stock Exchange panel: 2,332,531 rows from 2017-01-04 to 2021-12-03.

- Train: 2017-01-04 → 2020-12-21 (1,866,532 rows)
- Test: 2020-12-22 → 2021-12-03 (465,999 rows)
- Train coverage: 1,997 securities

After missing-OHLC cleanup and feature engineering, the final frames contain 1,820,193 train rows and 464,730 test rows with 22 features each.

Features include temporal fields, leak-free smoothed target encoding for `SecuritiesCode`, 1d/5d/20d returns, intraday range and close/open ratios, log volume, volume ratio, rolling volatility, and cross-sectional ranks for return and volume.

Outliers: `ret_1d` is capped with IQR bounds learned from train and applied to test. The notebook also runs z-score removal as a diagnostic.

## Baseline results

Results from the baseline notebook only. It uses raw OHLCV features and the assignment's deliberately leaky preprocessing, so the numbers are not comparable to a leak-free model.

| Model | MSE | RMSE | MAE |
| --- | ---: | ---: | ---: |
| SVR | 0.000638 | 0.025253 | 0.017038 |
| LSTM | 0.000923 | 0.030387 | 0.022570 |

Metrics are on the final test split (49,869 rows), in the original target scale after inverse transform.

## Run the notebooks

Dependencies: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, and `tensorflow`.

1. Put `stock_prices.csv` next to each notebook (or update the path at the top of the notebook).
2. Open the notebook and run all cells.

`Main_Notebook.ipynb` writes `train.csv` and `test.csv` into its working folder; both are ignored by git. `assignment3_baseline.ipynb` expects `DATA_PATH = "train_files/stock_prices.csv"` by default, so change that path to your local file.

Notebooks are written in Indonesian.

## My part

Kenji Ratanaputra — outlier handling and notebook integration/formatting. Datsai Kel-1 team project.

[Portfolio](https://kenjiratanaputra.vercel.app) · [GitHub](https://github.com/Kenzi-GIT)
