# AetherSignal • AI-Powered Cross-Market Sentient Trading Orchestrator

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://SOHAIBELL.github.io)

![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram)
![MT5](https://img.shields.io/badge/MetaTrader%205-Integrated-000000?style=for-the-badge&logo=metamask)
![OpenAI](https://img.shields.io/badge/OpenAI%20GPT-4o-412991?style=for-the-badge&logo=openai)
![Claude](https://img.shields.io/badge/Claude%20API-3.5-7B5B7B?style=for-the-badge&logo=anthropic)
![Responsive](https://img.shields.io/badge/UI-Responsive-00C853?style=for-the-badge)
![Multilingual](https://img.shields.io/badge/Locale-12%20Languages-FF6D00?style=for-the-badge)
![24/7](https://img.shields.io/badge/Support-24%2F7-1565C0?style=for-the-badge)

> **"We do not trade the market — we converse with it. AetherSignal listens to the silence between candles, deciphers the noise, and whispers back with precision."**

---

## 📡 Overview – The Oracle of Modern Finance

**AetherSignal** is not your typical trading bot. It is a **sentient financial orchestration layer** that bridges artificial intelligence, macroeconomic intuition, and technical rigor into a single, autonomous decision-making engine. Inspired by the core architecture of `ai-mt5-trading-bot`, this system reimagines automation not as cold execution but as **intelligent collaboration** between human strategy and machine perception.

Imagine a system that:

- Reads global news like a financial analyst on caffeine.
- Analyzes over 15 technical indicators simultaneously — RSI, MACD, ATR, Bollinger Bands, Ichimoku, and more.
- Consults **both** OpenAI GPT-4o and Claude 3.5 for consensus-weighted decisions.
- Executes trades directly on MetaTrader 5 with sub-second latency.
- Communicates daily briefings, alerts, and performance summaries via **Telegram** — with a personally adaptive tone.

This is AetherSignal. Built for traders who want an edge, not a crutch.

---

## ⚙️ Core Features (Why This Exists)

### 🧠 Dual-AI Consensus Engine
AetherSignal is the first publicly architected trading bot to implement **AI arbitration**. Instead of relying on a single model, it queries both OpenAI GPT-4o and Claude 3.5 independently, then runs a **weighted consensus algorithm** to decide the final action.

- Reduces hallucination risk.
- Balances GPT's broad knowledge with Claude's nuanced reasoning.
- Configurable confidence thresholds.

### 📊 Technical Analysis Suite (15+ Indicators)
From classic to obscure, every indicator is pre-optimized for MT5:

| Category       | Indicators Included                          |
|----------------|---------------------------------------------|
| Trend          | EMA, SMA, Ichimoku, ADX, Parabolic SAR      |
| Momentum       | RSI, Stochastic, MACD, Williams %R          |
| Volatility     | Bollinger Bands, ATR, Keltner Channels      |
| Volume         | OBV, Volume Profile, Money Flow Index       |

### 📰 Macro & Sentiment Analysis
AetherSignal ingests RSS feeds, financial news APIs, and economic calendars. The AI interprets:

- Central bank policy shifts.
- Geopolitical risk scoring.
- Earnings sentiment.
- Natural language analysis of Fed minutes and ECB statements.

### 🗣️ Telegram Intelligence Layer
Receive **actionable briefings** in natural language. Not just "BUY EURUSD" — instead:

> *"Morning report: EUR/USD shows a bullish flag on the 4H. RSI is diverging upward. GPT confidence: 71%, Claude confidence: 68%. Consensus favors a long entry at 1.0872. I've placed a pending order. Will monitor for the 2PM US data release."*

### 🌐 Multilingual Global Interface
Configure output in English, Spanish, Portuguese, French, German, Japanese, Chinese (Simplified), Arabic, Russian, Korean, Italian, or Hindi. AetherSignal translates its reasoning into the user's preferred language while preserving financial terminology accuracy.

### 📱 Responsive Web Dashboard
A lightweight, mobile-friendly dashboard built with FastAPI + React (served via Telegram webhook). Check performance, open positions, and AI logs from any device.

---

## 🧩 System Architecture

```mermaid
graph TD
    A[User / Telegram Interface] --> B[AetherSignal Orchestrator]
    B --> C[News & Sentiment Scraper]
    B --> D[Macro Indicator Parser]
    B --> E[MT5 Data Connector]
    C --> F[OpenAI GPT-4o API]
    C --> G[Claude 3.5 API]
    D --> F
    D --> G
    E --> H[Technical Indicator Engine]
    H --> F
    H --> G
    F --> I[Consensus Weighting Module]
    G --> I
    I --> J[Decision Engine]
    J --> K[Risk Manager]
    K --> L[MT5 Execution Layer]
    L --> M[Trade Executed]
    M --> N[Post-Trade Logging & Reporting]
    N --> O[Telegram Summary]
    O --> A
```

---

## 🛠️ Example Profile Configuration

Below is a sample `profile.yaml` configuration defining trading personality, risk appetite, and AI behavior:

```yaml
profile_name: "midas_gold_2026"
base_currency: "EURUSD"
timeframe: "H4"
leverage: 50

risk_management:
  max_daily_loss: 2.5%            # percent of account equity
  max_concurrent_trades: 3
  trailing_stop: true
  atr_multiplier_stop: 1.5

ai_consensus:
  openai_model: "gpt-4o"
  claude_model: "claude-3-5-sonnet-20241022"
  consensus_confidence_threshold: 65   # % required to execute
  arbitration_mode: "weighted_average" # or "majority_vote"

indicators:
  rsi_period: 14
  rsi_overbought: 70
  rsi_oversold: 30
  macd_fast: 12
  macd_slow: 26
  macd_signal: 9

telegram:
  language: "en"
  notification_level: "detailed"     # brief, detailed, debug
  daily_summary_time: "08:00 UTC"

news_sources:
  - "https://rss.forexfactory.com"
  - "https://feeds.bloomberg.com"
  - "https://www.investing.com/rss"

exotic_rule: "never_trade_during_nfp"
```

---

## 🖥️ Example Console Invocation

```bash
# Launch AetherSignal with the "midas_gold_2026" profile
# in backtesting mode on 2024 data, then switch to live

python aether_signal.py \
  --profile profiles/midas_gold_2026.yaml \
  --mode backtest \
  --from 2024-01-01 \
  --to 2024-12-31 \
  --initial_capital 10000 \
  --verbose

# After validation, launch live:
python aether_signal.py \
  --profile profiles/midas_gold_2026.yaml \
  --mode live \
  --mt5_account 12345678 \
  --mt5_password "****" \
  --mt5_server "ICMarkets-Demo"
```

---

## 📦 Installation (Quick Start)

```bash
git clone https://github.com/your-org/aethersignal.git
cd aethersignal
pip install -r requirements.txt

# Configure your .env file with API keys:
cp .env.example .env
# Edit .env with OpenAI, Claude, MT5 credentials

python setup_profiles.py
```

---

## 🔐 API Integration

AetherSignal supports two leading large language models:

### OpenAI GPT-4o
- Set `OPENAI_API_KEY` in `.env`
- Model: `gpt-4o` (default) or `gpt-4-turbo`
- Optimized prompt structure: Financial analyst persona with chain-of-thought reasoning

### Claude 3.5 Sonnet
- Set `ANTHROPIC_API_KEY` in `.env`
- Model: `claude-3-5-sonnet-20241022`
- Optimized for longer context windows and nuanced financial interpretation

Both APIs are called in parallel. The system waits for both responses before initiating the consensus algorithm.

---

## 💻 Operating System Compatibility

| OS        | Support | Status        |
|-----------|---------|---------------|
| 🪟 Windows 10/11 | ✅ Full | Native MT5 support |
| 🍎 macOS Ventura+ | ✅ Full | Via Wine/Crossover |
| 🐧 Ubuntu 22.04+ | ✅ Full | Headless server mode |
| 🐧 Debian 12     | ✅ Full | Minimal install |
| 🐧 Arch Linux    | ⚠️ Community | Manual deps required |
| 🖥️ Raspberry Pi 5 | ✅ Limited | For monitoring only |

---

## 🤝 Support & Community

- **24/7 Support** – Our Telegram community and Dev team monitor around the clock. Open a ticket via the `/support` command inside the bot.
- **Documentation** – Full API reference, indicator explainers, and strategy guides available at docs folder.
- **Multilingual Help** – Support available in English, Spanish, Portuguese, French, German, and Japanese.

---

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## ⚠️ Disclaimer

**AetherSignal is provided for educational and research purposes only.**  
Trading foreign exchange, cryptocurrencies, and other financial instruments carries a high level of risk and may not be suitable for all investors. Past performance does not guarantee future results. **Do not trade with money you cannot afford to lose.**

The developers of AetherSignal make no guarantees regarding profitability, accuracy of AI predictions, or system availability. By using this software, you agree that you are solely responsible for your trading decisions. The system should be tested thoroughly on demo accounts before any live deployment.

*AetherSignal is not financial advice. Trade responsibly.*

---

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://SOHAIBELL.github.io)

---

**AetherSignal v2.0.1 — 2026 Edition**  
*Where logic meets intuition, and code converses with capital.*