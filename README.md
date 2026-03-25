# Multi-Trading Agent

A Python-based trading agent that scrapes news from X (Twitter), Yahoo Finance, and Google Finance, integrates with market data APIs (MarketStack, ApiLayer/Fixer, CoinLayer), uses Mistral AI for decision making based on live news and data, and incorporates world event monitoring for safer trades.

## Features

- News scraping from X (Twitter), Yahoo Finance, and Google Finance
- Market data retrieval from MarketStack, Fixer (currencies), and CoinLayer (cryptocurrencies)
- AI-powered decision making using Mistral AI
- RapidAPI TradingView idea import via TradingView API module
- World event monitoring (earthquakes, sanctions) for risk assessment
- Database storage for strategies and data
- Optimized for specific assets: USDJPY, EURUSD, USDCAD, US30, US100, XAUUSD, GBPUSD, BITCOIN, S&P 500, AUDUSD

## Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Set up API keys in `.env` file
3. Run the agent: `python src/main.py`

## Configuration

Edit `src/config.py` for settings.
