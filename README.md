# GeekTrade Pine Script Strategies

> **Free, open-source TradingView strategies — built for automated execution on Bybit.**  
> No code. No server. Run them live in 5 minutes with [GeekTrade](https://geektrade.online?utm_source=github&utm_medium=readme&utm_campaign=main).

[![TradingView](https://img.shields.io/badge/TradingView-Open%20Source-blue?logo=tradingview)](https://www.tradingview.com/u/grinaypps/)
[![Bybit](https://img.shields.io/badge/Exchange-Bybit-orange)](https://geektrade.online)
[![Telegram](https://img.shields.io/badge/Community-Telegram-2AABEE?logo=telegram)](https://t.me/+_Dsw8IQw5LpkZWNl)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## What is this?

This repository contains battle-tested **TradingView Pine Script strategies** developed by [GeekTrade](https://geektrade.online). Each strategy is:

- ✅ **Open-source** — full Pine Script source code included
- ✅ **Non-repainting** — signals are final at bar close
- ✅ **Automatable** — connect to Bybit in minutes via GeekTrade webhook
- ✅ **Backtested** — with real performance metrics and settings

---

## Strategies

| Strategy | Timeframe | Win Rate | Profit Factor | TradingView |
|---|---|---|---|---|
| [ETH Momentum Breakout](#eth-momentum-breakout-strategy) | 1H–8H | 56% | 3.08 | [View →](https://www.tradingview.com/script/T3t4yoJx-ETH-Momentum-Breakout-Strategy-geektrade-online/) |
| [Dump Reversal Peak Trail v2](#dump-reversal-peak-trail-v2-drpt) | 5–15m | — | — | [View →](https://www.tradingview.com/script/LBuOCi9s-Dump-Reversal-Peak-Trail-v2/) |

---

## ETH Momentum Breakout Strategy

**[📂 Full details & source →](strategies/eth-momentum-breakout/)**

A volatility-squeeze momentum breakout strategy designed for major crypto tokens (ETH, BTC, SOL) on 1H–8H timeframes. Detects compressed volatility, waits for explosive directional breakouts confirmed by volume and momentum, then rides the trend with adaptive risk management.

**Core philosophy:** take fewer, higher-conviction trades and let them ride.

### Performance (2H ETH, Oct 2020 – Feb 2026)

| Metric | Value |
|---|---|
| Net Profit | ~$29,700 on $10,000 **(+197%)** |
| CAGR | ~29% |
| Profit Factor | **3.08** |
| Win Rate | 56% |
| Max Drawdown | ~$4,200 (14% of peak) |
| Return / Max DD | **7.1×** |
| Trades/year | ~12 |
| Profitable years | 6 of 7 (only 2022 bear negative) |

### How entries work

A trade triggers only when **all 7 conditions align**:

1. **Volatility Squeeze** — Bollinger Bands compress inside Keltner Channels for ≥3 bars
2. **Breakout Confirmation** — price breaks BB + 0.3× ATR margin, candle body ≥40% of range
3. **Momentum** — linear regression of price vs SMA positive and accelerating
4. **Volume Spike** — volume > 1.8× 20-period SMA
5. **RSI Filter** — RSI(14) below 75 (longs) / above 25 (shorts)
6. **Daily Regime Filter** — price within 35% of 200-EMA, ATR in normal range
7. **Cooldown** — 12-bar wait after each exit

### Recommended settings (2H ETH)

```
BB/KC Length: 20/20    KC Mult: 1.5
Min Squeeze Duration: 3 bars
Volume Spike: 1.8×     Stop Loss: 2.0× ATR
TP2: 3.5× ATR          Trail: 2.5× ATR
Adaptive Regime: ON    Partial TP: OFF
```

---

## Dump Reversal Peak Trail v2 (DRPT)

**[📂 Full details & source →](strategies/dump-reversal-peak-trail-v2/)**

A non-repainting reversal strategy that buys capitulation dips and rides the rebound with a peak-retrace trailing exit. Detects single-bar dump anomalies that break the N-day low, then waits for the first confirmed green close — avoiding knife-catching.

Best suited for **liquid majors and top alts** on **5–15m charts**.

**Key features:**
- Detects single-bar dump anomalies (break of N-day low)
- Arms and waits for confirmed green close with flatness + minimum rebound filters
- Peak-retrace trailing exit (tracks highest close since entry)
- Cooldown prevents immediate re-entries

---

## How to Automate These Strategies on Bybit

You don't need to run a server or write any code. [GeekTrade](https://geektrade.online?utm_source=github&utm_medium=readme&utm_campaign=automate) connects TradingView alerts directly to your Bybit account via webhook.

**Setup takes ~5 minutes:**

1. **Add your Bybit account** to [GeekTrade](https://geektrade.online) (Demo or Live — auto-detected)
2. **Create a Signal Bot** — pick the strategy symbol, position size, and leverage
3. **Copy the webhook URL + JSON message** from the bot settings
4. **Create a TradingView alert** on the strategy → paste the webhook URL and message
5. **Done** — trades execute automatically when the strategy fires

```json
// Example TradingView alert message (GeekTrade format)
{
  "action": "{{strategy.order.action}}",
  "position": "{{strategy.market_position}}",
  "symbol": "ETHUSDT",
  "secret": "your-bot-secret",
  "stopLoss": 2,
  "takeProfit": 3.5
}
```

**[→ Full automation guide](docs/automate-with-geektrade.md)**

---

## Why GeekTrade?

| Feature | GeekTrade | Manual trading | Other bots |
|---|---|---|---|
| TradingView webhook | ✅ Native | ❌ | ✅ |
| No server needed | ✅ | ✅ | ❌ |
| Demo + Live auto-detect | ✅ | — | ❌ |
| Stop Loss / Take Profit | ✅ | Manual | Varies |
| Trailing stop | ✅ | Manual | Varies |
| Free demo tier | ✅ | — | Rarely |
| Open-source strategies | ✅ | — | ❌ |

---

## Community & Support

- 💬 **Telegram:** [t.me/+\_Dsw8IQw5LpkZWNl](https://t.me/+_Dsw8IQw5LpkZWNl) — live support, strategy discussion
- 🌐 **Website:** [geektrade.online](https://geektrade.online?utm_source=github&utm_medium=readme&utm_campaign=footer)
- 📊 **TradingView profile:** [tradingview.com/u/grinaypps](https://www.tradingview.com/u/grinaypps/)

---

## Disclaimer

These strategies are provided for **educational purposes only**. Past performance is not indicative of future results. Trading cryptocurrencies involves significant risk. Always use proper risk management and only trade with funds you can afford to lose.
