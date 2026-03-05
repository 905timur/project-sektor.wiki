# Project Sektor | AI Trading Agent for Crpyto.com Exchange (Survival Mode)

> **⚠️ IMPORTANT: This agent is for educational and research purposes only.**
>
> - **Not Financial Advice:** This software is not investment advice, financial
>   advice, or trading advice.
> - **High Risk:** Trading cryptocurrencies carries substantial risk of loss.
>   You can lose your entire investment.
> - **Past Performance:** Past performance does not guarantee future results.
> - **Paper Trading Default:** This agent runs in paper trading mode by default
>   for a reason. Always test thoroughly with paper trading before using real
>   funds.
> - **Use at Your Own Risk:** The author(s) are not responsible for any losses
>   incurred while using this software.

A Python-based crypto trading agent that identifies and trades **imbalance
patterns** (Fair Value Gaps and Order Blocks) in cryptocurrency markets using
AI-powered analysis. The agent is designed for capital preservation with strict
risk controls.

---

## Table of Contents

- [What This Agent Does](#what-this-agent-does)
- [How It Works: The Decision Pipeline](#how-it-works-the-decision-pipeline)
- [Tools & Technologies Used](#tools--technologies-used)
- [Key Features](#key-features)
- [Risk Protections](#risk-protections)
- [Configuration](#configuration)
- [Setup](#setup)

---

## What This agent Does

This agent scans cryptocurrency markets for **imbalance patterns** — Fair Value
Gaps (FVGs) and Order Blocks (OBs) where price is likely to retrace and reverse.
When detected, it uses AI to analyze the opportunity and execute trades
autonomously.

### Two Types of Imbalances

| Type                 | Timeframe | Description                                             | Target Hold |
| -------------------- | --------- | ------------------------------------------------------- | ----------- |
| **Daily Imbalance**  | 1D        | FVG/OB on daily chart, scanned with 4H precision        | 1–2 days    |
| **Weekly Imbalance** | 1W        | Major FVG/OB on weekly chart, scanned with 1D precision | ~1 week     |

The agent can hold **one Daily position** and **one Weekly position
simultaneously**.

---

## How It Works: The Decision Pipeline

The agent runs a continuous pipeline every 5 minutes:

```
1. CHECK DAILY LIMITS
   └─> Reset daily API costs if new day

2. MANAGE EXISTING POSITIONS
   └─> Check SL/TP for open daily & weekly positions
   └─> Close if stop-loss or take-profit hit

3. CHECK WATCHLIST (Priority)
   └─> For each tracked opportunity:
       ├─> A. FETCH MULTI-TIMEFRAME DATA
       ├─> B. CHECK RETRACEMENT (Has price entered the FVG/OB zone?)
       ├─> C. DEEPSEEK SCREENING (Quick go/no-go decision)
       └─> D. OPUS ANALYSIS (Only if DeepSeek approved)

4. SCAN FOR NEW OPPORTUNITIES (if capacity exists)
   └─> Detect FVGs and Order Blocks
   └─> Add to Watchlist
```

---

## Tools & Technologies Used

### Exchange Interaction

- **CCXT** — Unified library for crypto exchange APIs (Crypto.com)

### Technical Analysis

- **Pandas-TA** — Technical indicators (RSI, Bollinger Bands, MACD, ATR, EMA,
  ADX)

### AI Decision Making

- **DeepSeek R1** (free via OpenRouter) — Pre-screening layer
- **Claude Opus 4.5** — Full analysis and trading decisions

### News Sentiment

- **RSS News Client** — Real-time crypto news from 7 sources

### Notifications

- **Telegram Bot** — Real-time alerts

### Data Management

- **SQLite** — Trade history
- **JSON** — State and beliefs
- **SurrealDB** — Shadow layer for AI context retrieval

---

## Key Features

### 1. Fair Value Gap (FVG) Detection

- **Bullish FVG**: Candle 1 High < Candle 3 Low (gap up)
- **Bearish FVG**: Candle 1 Low > Candle 3 High (gap down)

### 2. Order Block (OB) Detection

- **Bullish OB**: Last bearish candle before a strong move up (>2x ATR)
- **Bearish OB**: Last bullish candle before a strong move down (>2x ATR)

### 3. Market Regime Detection

| Regime            | Condition                   |
| ----------------- | --------------------------- |
| **TRENDING_UP**   | ADX > 25, price above EMA50 |
| **TRENDING_DOWN** | ADX > 25, price below EMA50 |
| **VOLATILE**      | ATR > 1.5x average ATR      |
| **RANGING**       | Default state               |

### 4. Multi-Timeframe Analysis

| Position Type | Primary TF | Context TF |
| ------------- | ---------- | ---------- |
| Daily         | 1D         | 4H         |
| Weekly        | 1W         | 1D         |

### 5. Regime-Based Position Sizing

| Condition            | Size                        |
| -------------------- | --------------------------- |
| Normal conditions    | 45% of capital per position |
| Volatile market      | 22.5% (50% reduction)       |
| Counter-trend trades | 22.5% (50% reduction)       |

### 6. News Sentiment Integration

- 7 RSS sources with sentiment analysis
- Integrated into LLM prompts

### 7. Fear & Greed Index

- Fetched from alternative.me API

### 8. DeepSeek Pre-Screening Layer

- Two-stage AI: DeepSeek (free) → Opus (paid)
- Cost optimization by screening before expensive calls

---

## Risk Protections

| Protection           | Value       | Description                               |
| -------------------- | ----------- | ----------------------------------------- |
| **Daily Cost Limit** | $1.00 max   | Stops LLM calls if API costs exceed limit |
| **Spread Limit**     | 0.5% max    | Aborts trade if bid-ask spread too wide   |
| **Min Volume**       | $1M USD min | Aborts trade if 24h volume too low        |
| **Max Drawdown**     | 10% weekly  | Loss limit to prevent large drawdowns     |
| **Position Size**    | 45% capital | Leaves buffer for managing positions      |
| **Paper Trading**    | Default ON  | All trades simulated unless disabled      |

---

## Configuration

The agent can be configured via **web UI** or by editing the config file.

### Web UI (Recommended)

The easiest way to configure the agent is via the built-in web dashboard:

```bash
# Run the web UI
python -m ui.main
# Then open http://localhost:8000
```

Navigate to the **Settings** page to configure:

- Trading pairs (e.g., BTC/USDT, ETH/USDT)
- Risk settings (max position size, stop-loss %, take-profit %)
- AI model selection and API keys
- Paper trading vs live trading mode
- Daily API cost limits
- Notification preferences

### Config File

All settings are in [`files/config.py`](files/config.py):

```python
# Trading Pairs
PAIRS = ["BTC/USDT", "ETH/USDT", "SOL/USDT", "DOGE/USDT", "XRP/USDT", "ADA/USDT", "AVAX/USDT", "LINK/USDT"]

# Timeframes
TIMEFRAMES = {"daily": "1d", "weekly": "1w"}

# Position Sizing
POSITION_SIZE_PERCENT = 0.45  # 45% per position

# Risk Controls
SPREAD_LIMIT_PERCENT = 0.5
COST_LIMIT_DAILY_USD = 1.00
MAX_DRAWDOWN_WEEKLY_PERCENT = 0.10

# Paper Trading
PAPER_TRADING = True
PAPER_TRADING_INITIAL_BALANCE = 50.0
```

---

## Setup

### 1. Install Dependencies

```bash
pip install -r files/requirements.txt

# For UI (optional)
pip install fastapi uvicorn jinja2
```

### 2. Environment Variables

Create a `.env` file in the project root:

```env
# Exchange API (Crypto.com)
CRYPTO_COM_API_KEY=your_api_key
CRYPTO_COM_API_SECRET=your_api_secret

# AI Providers
ANTHROPIC_API_KEY=your_anthropic_key
OPENROUTER_API_KEY=your_openrouter_key  # For DeepSeek screening (free)

# Notifications
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

### 3. Run

```bash
# Run the main trading agent
python files/main.py

# Or run with the web UI
python -m ui.main
# Then open http://localhost:8000
```

The agent starts in **Paper Trading mode** by default with a $50 simulated
balance. To enable real trading, set `PAPER_TRADING = False` in
[`files/config.py`](files/config.py).
