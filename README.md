# Time-Series-Forecasting

Notebooks that forecast pharmaceutical sales quantities for eight drug
categories, using ARIMA and several neural networks (dense, LSTM, CNN and
CNN-LSTM).

The notebooks contain no written problem statement; the description above is
taken from their code. Everything below comes from the notebooks and their saved
outputs. Nothing was re-run for this README. Numbers in square brackets, such as
[94], are cell positions counted from 0, including markdown cells.

> **Read the [limitations](#limitations) before using any result.** Most of the
> neural-network notebooks give the model the value it is asked to predict, so
> their low errors do not measure forecasting accuracy.

## Data

The data is not included in this repository. The notebooks read these files from
the Kaggle dataset mounted at `/kaggle/input/pharma-sales-data/`:

| File | Used for modelling in | Shape and dates shown in outputs |
|---|---|---|
| `salesdaily.csv` | `pharmasales_daily (1).ipynb`, `pharmalytics_mlp_cnn.ipynb` | 2,106 rows, 2014-01-02 to 2019-10-08 |
| `salesweekly.csv` | `time_series_forecasting`, `time-series-forecasting (2).ipynb`, `pharma-finale (1).ipynb` | 302 rows, 2014-01-05 to 2019-10-13 |
| `salesmonthly.csv` | `pharmalytics-lstm.ipynb` | 70 rows, 2014-01-31 to 2019-10-31 |
| `saleshourly.csv` | none (loaded and previewed in `pharmalytics-lstm.ipynb`) | not shown |

Each file has a date column, `datum`, and one quantity column per category:
`M01AB`, `M01AE`, `N02BA`, `N02BE`, `N05B`, `N05C`, `R03`, `R06`. The code calls
these ATC categories. The daily and hourly files also have `Year`, `Month`,
`Hour` and `Weekday Name`.

**Source:** the notebook metadata records Kaggle dataset ID `466126` (version ID
`875246`), and the input path gives the name `pharma-sales-data`. The notebooks
do not state the dataset's author, licence or original source.

## Notebooks

| File | Data | What it does |
|---|---|---|
| `pharmasales_daily (1).ipynb` | Daily, `M01AB` only | ADF stationarity test, `auto_arima` order search, ARIMA(1,0,1) fit and a 100-step forecast plot. Starts a hyperparameter search with Mango that is not finished: the last executed cell [22] ends in a `NameError`. |
| `pharmalytics_mlp_cnn.ipynb` | Daily, all categories | Turns 2018 sales into 30-day input windows with a target 281 days ahead, then compares an MLP, a CNN and a CNN-LSTM. |
| `pharmalytics-lstm.ipynb` | Monthly, all categories stacked | Trains one three-layer LSTM (256 units per layer) and plots predictions and a 30-step future forecast. |
| `time_series_forecasting` | Weekly, one model per category | Plots the data, then trains a dense network for each category and plots test predictions and a 50-step forecast. This is a Jupyter notebook without the `.ipynb` extension; its first cell links to [the Kaggle version](https://www.kaggle.com/code/anuragsinha05/time-series-forecasting?scriptVersionId=171569451). |
| `time-series-forecasting (2).ipynb` | Weekly, one model per category | Later variant of `time_series_forecasting`. Adds test metrics for `M01AE`, 165-step forecasts with random noise added, and saves each model as `.h5`. |
| `pharma-finale (1).ipynb` | Weekly, one model per category | Variant of the same workflow that replaces several dense networks with stacked LSTMs. |

## Results

Values are copied from saved outputs and rounded to four decimals. Results from
different notebooks are **not comparable**: they use different data, scales and
splits.

### ARIMA: `pharmasales_daily (1).ipynb`

Daily `M01AB`:

| Output | Value | Cell |
|---|---|---|
| ADF statistic (p-value) | -8.2794 (0.000000) | [7] |
| Order chosen by `auto_arima` | ARIMA(1,0,1) | [8] |
| AIC of the fitted ARIMA(1,0,1) | 10148.307 | [11] |
| RMSE | 2.7629 | [16] |
| MSE | 7.6335 | [17] |
| MAE | 2.2149 | [17] |

There is no held-out test set; see [limitations](#limitations).

### MLP, CNN and CNN-LSTM: `pharmalytics_mlp_cnn.ipynb`

RMSE in sales units, on 1,444 training and 963 validation windows:

| Model | Train RMSE | Validation RMSE | Cell |
|---|---|---|---|
| MLP | 11.5696 | 11.2553 | [76] |
| CNN | 8.3690 | 9.1106 | [77] |
| CNN-LSTM | 8.2218 | 8.6157 | [78] |

This is the only side-by-side comparison of models in the repository. CNN-LSTM
has the lowest validation RMSE. The notebook splits off 2019 as a test set but
saves no score on it.

### LSTM: `pharmalytics-lstm.ipynb`

| | Loss (MAE, standardised units) | Cell |
|---|---|---|
| Train | 0.0284 | [35] |
| Validation | 0.0306 | [35] |

The test predictions are only plotted; no test metric is saved. The same cell
also prints separate MAE, MSE and RMSE values, which are left out here because
they are miscalculated (see [limitations](#limitations)).

### Weekly models, one per category

Test metrics in sales units, on the last 57 weeks. These are the only ones saved:

| Notebook | Category | MSE | MAE | RMSE | Cell |
|---|---|---|---|---|---|
| `time_series_forecasting` | `M01AB` | 3.2660 | 1.4016 | 1.8072 | [94] |
| `time-series-forecasting (2).ipynb` | `M01AB` | 3.1193 | 1.4098 | 1.7662 | [93] |
| `time-series-forecasting (2).ipynb` | `M01AE` | 3.6796 | 1.5853 | 1.9182 | [110] |
| `pharma-finale (1).ipynb` | `M01AB` | 2.2487 | 0.7394 | 1.4996 | [98] |

No test metrics are saved for the other categories, only plots.

Train / validation loss (MSE plus L2 penalty where the model uses one,
standardised units), printed after the first of two training rounds:

| Section | `time_series_forecasting` | `time-series-forecasting (2).ipynb` | `pharma-finale (1).ipynb` |
|---|---|---|---|
| `M01AB` | 0.0687 / 0.0592 | 0.1013 / 0.0842 | 0.1444 / 0.0963 |
| `M01AE` | 0.0848 / 0.0812 | 0.1070 / 0.1097 | 0.1214 / 0.1323 |
| `N02BA` | 0.0346 / 0.0254 | 0.0715 / 0.0759 | 0.1169 / 0.0760 |
| `N02BE` | 0.1131 / 0.1159 | 0.1087 / 0.1191 | 0.1574 / 0.2093 (from an earlier run) |
| `N05B` (actually `N02BE` data) | 0.1032 / 0.1099 | 0.1060 / 0.1070 | 0.1480 / 0.1951 |
| `N05C` | 0.1123 / 0.1335 | 0.1135 / 0.1157 | 0.0914 / 0.1031 |
| `R03` | 0.0937 / 0.1314 | 0.0783 / 0.1078 | 0.3370 / 0.5298 |
| `R06` | 0.1181 / 0.1089 | 0.0939 / 0.0972 | 0.1179 / 0.1318 |

## Limitations

These come from reading the code and affect how far the results can be trusted.

- **The target is also an input** in the three weekly notebooks and
  `pharmalytics-lstm.ipynb`. Only `datum` is dropped from the features, so
  `Quantity` stays in, and the target is the `Quantity` of the same row. The
  models are scored on reproducing a number they were given.
- **The ARIMA errors are not forecast errors.** The model is fitted on the whole
  series, then a forecast for the 2,106 days *after* the data ends is compared
  with the 2,106 historical days.
- **`pharmalytics_mlp_cnn.ipynb` mixes categories.** The 281-day shift is applied
  to all categories stacked together, and the code does not check that the target
  belongs to the same category as the input. Given 365 days for each of eight
  categories, only 440 of the 2,407 windows have a target from their own category.
  Training and validation windows are also split at random, not by time.
- **The extra metrics in `pharmalytics-lstm.ipynb` are miscalculated.** Cells [34]
  and [35] subtract a one-dimensional array from a two-dimensional one, so every
  prediction is compared with every target. This is why the printed MAE differs
  from the MAE loss.
- **`N05B` is never modelled in the weekly notebooks.** That section uses the
  `N02BE` column. The plots for `N05C`, `R03` and `R06` also show `M01AE`.
- **`N02BA` in `time-series-forecasting (2).ipynb`** builds a new network but
  returns the existing `M01AB` model, which is then trained further.
- **Some code in `pharma-finale (1).ipynb` does not match its saved output.** For
  `M01AE`, `N02BE`, `N05C` and `R06` the code defines LSTM layers, but the saved
  model summaries show dense networks. The `N02BE` losses were printed before
  the saved training run. The `N02BA` and `R06` sections also use names the
  notebook never defines (`create_ann_model`, `X_train`), so it will not run from
  top to bottom as saved.

## Running the notebooks

```bash
pip install -r requirements.txt jupyter
```

The saved notebooks used Python 3.10.13 (Kaggle) and 3.11.7
(`pharmasales_daily (1).ipynb`). `requirements.txt` pins only the versions shown
in a notebook output.

Outside Kaggle, download the dataset and change the `read_csv` paths.
`pharmasales_daily (1).ipynb` reads from a local Windows path that must be
changed on any other machine. The `.h5` files are saved to `/kaggle/working/`
and the current directory.
