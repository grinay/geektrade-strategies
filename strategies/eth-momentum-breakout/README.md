# ETH Momentum Breakout Strategy

> Volatility-squeeze momentum breakout for major crypto tokens on 1H–8H timeframes.  
> **[View on TradingView →](https://www.tradingview.com/script/T3t4yoJx-ETH-Momentum-Breakout-Strategy-geektrade-online/)**  
> **[Automate on Bybit with GeekTrade →](https://geektrade.online?utm_source=github&utm_medium=strategy&utm_campaign=eth_breakout)**

---

## Strategy Overview

This strategy identifies **volatility squeezes** — periods where Bollinger Bands compress inside Keltner Channels — then trades explosive breakouts confirmed by momentum and volume. An adaptive regime classifier (HOT / NORMAL / COLD) scales risk parameters based on market conditions.

**Best suited for:** ETH, BTC, SOL, AVAX, LINK  
**Recommended timeframe:** 2H (also tested on 1H, 4H, 8H)  
**Direction:** Long Only (default) / Long & Short

---

## Performance (2H ETH — Oct 2020 to Feb 2026)

| Metric | Value |
|---|---|
| Net Profit | ~$29,700 on $10,000 |
| Return | **+197%** |
| CAGR | ~29% / year |
| Profit Factor | **3.08** |
| Win Rate | 56% |
| Avg Win / Avg Loss | **2.4×** |
| Max Drawdown | ~$4,200 (14% of peak equity) |
| Return / Max DD Ratio | **7.1×** |
| Avg trades per year | ~12 |
| Profitable years | **6 of 7** (only 2022 was negative) |

---

## Entry Conditions — All 7 Must Align

### 1. Volatility Squeeze (TMM Squeeze)
- Bollinger Bands (20-period, 2.0× StdDev) compress **inside** Keltner Channels (20-period, 1.5× ATR)
- Squeeze must persist for at least **3 bars**
- Breakout must occur within **6 bars** of squeeze release

### 2. Breakout Confirmation
- Price breaks above upper BB + **0.3× ATR margin** (longs)
- Price breaks below lower BB − margin (shorts)
- Candle body must be **≥40% of total range** — filters wicks, ensures conviction

### 3. Momentum Confirmation
- Linear regression of price deviation from 12-period SMA must be **positive and accelerating**
- Confirms the breakout has directional force, not just a spike

### 4. Volume Spike
- Volume must exceed **1.8× its 20-period SMA**
- Ensures institutional participation behind the move

### 5. RSI Extreme Filter
- RSI(14) must be **< 75** for longs / **> 25** for shorts
- Prevents entries at overbought or oversold extremes

### 6. Daily Regime Filter
- **EMA Distance:** Price within 35% of 200-EMA on daily chart
- **Volatility Regime:** ATR between 0.3× and 1.5× of its 100-period average
- Blocks parabolic tops, capitulation crashes, and dead markets

### 7. Cooldown
- **12-bar wait** after each exit
- Prevents revenge trading after a loss

---

## Adaptive Regime (ML-Lite Decision Tree)

At entry, the market is classified and **locked** for the trade's duration:

| Regime | Conditions | Effect |
|---|---|---|
| **HOT** | Vol Rank >60th pctl AND Trend Score >1.5 ATR | TP/SL/Trail scaled **×1.35**, stagnation timeout 15 bars |
| **NORMAL** | Everything else | Default parameters, stagnation timeout 10 bars |
| **COLD** | Vol Rank <30th pctl OR Trend Score <0.5 ATR | TP/SL/Trail scaled **×0.75**, stagnation timeout 7 bars |

The same entry signal gets aggressive management in trending markets and defensive management in choppy ones.

---

## Exit Mechanisms (5 Independent)

| Exit | Trigger |
|---|---|
| **Take Profit (TP2)** | 3.5× ATR from entry (4.7× hot, 2.6× cold) |
| **ATR Trailing Stop** | 2.5× ATR trailing, only ratchets favorably |
| **Breakeven Stop** | After 1.2× ATR profit → stop moves to entry + 0.2 ATR |
| **Stagnation Exit** | Trade hasn't moved 0.5× ATR in regime-dependent bars (10 normal) |
| **Timeout** | 100 bars maximum (~8 days on 2H) |

---

## Recommended Settings

### 2H — Best Tested (Recommended)
```
Direction:            Long Only
Commission:           0.1%
BB / KC Length:       20 / 20
KC Multiplier:        1.5
Min Squeeze Duration: 3 bars (= 6 hours)
Volume Spike:         1.8×
Stop Loss:            2.0× ATR
Take Profit (TP2):    3.5× ATR
Trailing Stop:        2.5× ATR
Breakeven Threshold:  1.2× ATR
Cooldown:             12 bars (= 24 hours)
Stagnation:           10 bars (= 20 hours)
Max Vol Ratio:        1.5×
Adaptive Regime:      ON
Partial TP:           OFF
```

### 1H — Faster, more trades
```
Min Squeeze Duration: 5–6 bars
Cooldown:             20–24 bars
Stagnation:           18–20 bars
Max Bars In Trade:    200
Volume Spike:         2.0×
```

### 4H — Slower, higher conviction
```
Min Squeeze Duration: 2 bars
Cooldown:             6 bars
Stagnation:           5–6 bars
Max Bars:             50
Stop Loss:            1.8× ATR
```

### 8H — Swing trading
```
Min Squeeze Duration: 2 bars
Cooldown:             3 bars
Stagnation:           3 bars
Max Bars:             25
TP2:                  4.0–4.5× ATR
Trail:                3.0× ATR
```

---

## Applying to Other Tokens

- Change symbol to Bybit perpetual: `BYBIT:BTCUSDT.P`, `BYBIT:SOLUSDT.P`
- **Smaller-cap tokens:** higher Volume Spike (2.0–2.5×), tighter Max Vol Ratio (1.2–1.3×)
- **BTC:** same parameters work well
- **SOL and others:** consider wider SL (2.5× ATR) for higher intraday volatility
- If using Crypto Fundamentals module: update IntoTheBlock tickers (e.g., `INTOTHEBLOCK:BTC_ACTIVEADDRESSES`)

---

## Optional Modules (off by default)

| Module | Description |
|---|---|
| **Partial Take-Profit** | Exit portion at TP1 (1.5× ATR), let rest ride. Reduces variance but caps big winners. |
| **Runner Mode** | After partial TP, removes TP2 ceiling — rides trail indefinitely. Requires Partial TP on. |
| **HTF Trend Filter** | Requires price above/below higher-TF EMA with slope. Additional trend confirmation. |
| **Crypto Fundamentals** | Filters via IntoTheBlock on-chain data (active addresses, large tx count, sentiment). |
| **Session Filter** | Restrict trading to specific hours. |

---

## Automate This Strategy

**[→ Connect to Bybit via GeekTrade](https://geektrade.online?utm_source=github&utm_medium=strategy&utm_campaign=eth_breakout)**

1. Add your Bybit account (Demo or Live — auto-detected)
2. Create a Signal Bot for ETHUSDT with your position size and leverage
3. Copy the webhook URL and JSON message
4. In TradingView: create an alert on this strategy → paste webhook URL and message
5. Done — trades fire automatically

```json
{
  "action": "{{strategy.order.action}}",
  "position": "{{strategy.market_position}}",
  "symbol": "ETHUSDT",
  "secret": "your-bot-secret",
  "stopLoss": 2,
  "takeProfit": 3.5,
  "trailingStopCallback": 2.5
}
```

---

## Disclaimer

Past performance is not indicative of future results. Use at your own risk with proper position sizing.
