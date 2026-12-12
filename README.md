# Share Price Predictions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

An exploratory time-series analysis project for forecasting Tata Power stock closing prices using ARIMA, Long Short-Term Memory (LSTM), and Simple Recurrent Neural Network (RNN) models.

> **Important:** This project is for educational and research purposes only. It does not constitute financial advice or a recommendation to buy or sell securities. Past market performance does not guarantee future results.

## Project Overview

The repository contains historical daily market data for Tata Power (`TATAPOWER.NS`) and a Jupyter notebook that performs:

- Data loading and cleaning
- Missing-value interpolation
- Stationarity analysis and differencing
- ACF and PACF analysis
- ARIMA forecasting
- LSTM-based sequence modeling
- Simple RNN modeling
- Visual comparison of actual and predicted closing prices

## Dataset

The `TATAPOWER.NS.csv` file contains 2,716 daily observations from **June 10, 2011 through June 9, 2022**.

| Column | Description |
|---|---|
| `Date` | Trading date |
| `Open` | Opening price |
| `High` | Highest price during the trading day |
| `Low` | Lowest price during the trading day |
| `Close` | Closing price |
| `Adj Close` | Closing price adjusted for corporate actions |
| `Volume` | Number of shares traded |

The dataset was originally sourced from Yahoo Finance. Trading holidays and weekends are not represented as observations.

## Models

### ARIMA

The ARIMA section applies differencing and examines autocorrelation and partial autocorrelation plots to identify model parameters. It compares candidate ARIMA configurations and provides confidence intervals for future forecasts.

### LSTM

The LSTM model treats the previous ten trading-day closing values as input sequences and learns to predict the following closing value.

### Simple RNN

A Simple RNN provides an additional neural-network baseline for sequence prediction and is compared with the ARIMA and LSTM approaches.

Model selection should be based on a reproducible train/test split and out-of-sample metrics. Neural-network outputs and accuracy can vary between runs unless a fixed random seed and deterministic configuration are used.

## Getting Started

### Prerequisites

- Python 3.9 or newer
- `pip`
- Jupyter Notebook or JupyterLab

### Installation

Clone the repository:

```bash
git clone https://github.com/jshivamds272/Share-Price-Predictions.git
cd Share-Price-Predictions
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate the environment with:

```powershell
.venv\Scripts\activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Run the Analysis

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Open `Tata Power Share Price Prediction.ipynb` and run the cells from top to bottom.

## Project Structure

```text
.
├── Tata Power Share Price Prediction.ipynb  # Data analysis and forecasting notebook
├── TATAPOWER.NS.csv                         # Historical daily stock data
├── requirements.txt                         # Python dependencies
├── CONTRIBUTING.md                          # Contribution guidelines
├── LICENSE                                  # MIT license
└── README.md                                # Project documentation
```

## Reproducibility

For consistent experiments:

1. Use the pinned dependencies in `requirements.txt`.
2. Keep the dataset unchanged.
3. Set a fixed random seed before training neural-network models.
4. Record the Python and library versions used for each run.
5. Report out-of-sample error metrics, not only visual results.

## Limitations

- Stock markets are influenced by factors that are not captured by historical OHLCV data.
- The notebook is exploratory and should not be used as an automated trading system.
- The comparison does not include transaction costs, slippage, market risk, or live deployment considerations.
- Results may differ due to library API changes, data revisions, or nondeterministic training.

## Contributing

Contributions are welcome. Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting changes.

## License

This project is licensed under the [MIT License](LICENSE).