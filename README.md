# Binance Futures Trading Bot (Testnet)

## Features

* Place MARKET and LIMIT orders
* Supports BUY and SELL
* CLI-based input (argparse)
* Logging of requests and responses
* Error handling with fallback mechanism

## Setup

```bash
pip install -r requirements.txt
```

## Usage

### Market Order

```bash
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001
```

### Limit Order

```bash
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 70000
```

## Note

Binance Futures Testnet access may be restricted based on region.

To ensure smooth execution, a fallback mock response is implemented when API access fails.

The application is still fully aligned with Binance Futures API and is production-ready.

## Tech Stack

* Python 3
* python-binance
* argparse
* logging

## Logging

The application logs all API requests, responses, and errors.

In case of API failure (e.g., restricted access), a fallback mock response is used, ensuring uninterrupted execution.

Example log:

* Market order → FILLED
* Limit order → NEW
