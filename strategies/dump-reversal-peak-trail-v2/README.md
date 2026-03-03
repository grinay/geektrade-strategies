# Dump Reversal Peak Trail v2 (DRPT)

> Non-repainting capitulation reversal strategy with peak-retrace trailing exit.  
> **[View on TradingView →](https://www.tradingview.com/script/LBuOCi9s-Dump-Reversal-Peak-Trail-v2/)**  
> **[Automate on Bybit with GeekTrade →](https://geektrade.online?utm_source=github&utm_medium=strategy&utm_campaign=drpt_v2)**

---

## Strategy Overview

DRPT v2 buys **capitulation dips** and rides the rebound with a peak-retrace trailing exit. It detects single-bar dump anomalies that break the N-day low, then arms and waits for a confirmed green close before entering — avoiding knife-catching.

**Best suited for:** Liquid majors (BTC, ETH) and top altcoins  
**Recommended timeframe:** 5–15 minute charts  
**Direction:** Long Only

---

## How It Works

### Entry Logic

1. **Dump Detection** — A single bar breaks the N-day low (configurable lookback based on prior daily bars)
2. **Arm** — Strategy enters an "armed" state, watching for reversal
3. **Entry Confirmation** — Waits for the first green close that passes:
   - **Flatness filter** — prevents entry after continued selling
   - **Minimum rebound filter** — requires a meaningful bounce off the low
   - This combination avoids catching a falling knife

### Exit Logic

- **Peak tracking** — Once in a trade, records the highest close since entry
- **Minimum profit gate** — trailing exit only activates after minimum profit threshold is reached
- **Peak-retrace exit** — exits when price retraces a configurable % from the tracked peak
- **Cooldown** — prevents immediate re-entries after an exit

---

## Key Features

- ✅ **Non-repainting** — all signals are based on confirmed bar closes
- ✅ **Knife-catching protection** — dual flatness + rebound confirmation
- ✅ **Adaptive trailing** — peak-retrace trails actual highs, not a fixed ATR
- ✅ **Cooldown** — prevents overtrading after reversals
- ✅ **Highly configurable** — tune anomaly threshold, flatness, rebound, and trail per symbol

---

## Tuning Guide

| Parameter | Purpose | Starting point |
|---|---|---|
| Anomaly Threshold | How extreme the dump must be to qualify | Lower = more signals, higher = fewer/stronger |
| N-day Lookback | How many prior daily bars define the "low" | 3–7 days typical |
| Flatness Filter | How flat the bar must be post-dump | Prevents entering mid-dump |
| Min Rebound | Minimum bounce % before entry | 0.3–0.8% |
| Min Profit for Trail | Profit required before trail activates | 0.5–1.5% |
| Peak Retrace % | How much to allow retracing from peak | 0.3–1.0% |
| Cooldown Bars | Bars to wait after exit | 3–10 |

> **Tip:** For smaller-cap, more volatile tokens, widen the anomaly threshold and increase the min rebound filter to avoid false signals.

---

## Recommended Symbols

Works best on **liquid perpetual futures** where dumps are sharp and reversals are clean:

| Symbol | Venue | Notes |
|---|---|---|
| BTCUSDT | Bybit | Most reliable signals |
| ETHUSDT | Bybit | High liquidity |
| SOLUSDT | Bybit | Slightly wider parameters |
| BNBUSDT | Bybit | Good for 5m |
| Top 20 alts | Bybit | Tune threshold per symbol |

---

## Automate This Strategy

**[→ Connect to Bybit via GeekTrade](https://geektrade.online?utm_source=github&utm_medium=strategy&utm_campaign=drpt_v2)**

1. Add your Bybit account (Demo or Live — auto-detected)
2. Create a Signal Bot for your chosen symbol
3. Copy the webhook URL and JSON message
4. In TradingView: create an alert on DRPT → paste webhook URL and message
5. Done — the strategy executes automatically when a dump reversal fires

```json
{
  "action": "{{strategy.order.action}}",
  "position": "{{strategy.market_position}}",
  "symbol": "BTCUSDT",
  "secret": "your-bot-secret"
}
```

---

## Disclaimer

Past performance is not indicative of future results. Use at your own risk with proper position sizing.
