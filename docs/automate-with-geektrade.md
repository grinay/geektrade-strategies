# How to Automate TradingView Strategies on Bybit with GeekTrade

This guide shows you how to connect any Pine Script strategy in this repo to your Bybit account using [GeekTrade](https://geektrade.online?utm_source=github&utm_medium=docs&utm_campaign=automate_guide) — no server, no code, no monthly VPS fees.

---

## Prerequisites

- A [Bybit account](https://www.bybit.com) (Demo or Live)
- A [TradingView account](https://www.tradingview.com) (free tier works for webhooks on paid plans; Pro+ required for webhook alerts)
- A [GeekTrade account](https://geektrade.online) (free demo tier available)

---

## Step 1 — Connect Your Bybit Account

1. Sign in to [GeekTrade](https://geektrade.online)
2. Click **Add Exchange** → select Bybit
3. Enter your Bybit API Key and Secret
4. GeekTrade **auto-detects** whether it's a Demo or Live key — no toggle needed
5. Your balance appears immediately after validation

**How to create a Bybit API key:**
- Demo key: [Bybit Demo Trading docs](https://bybit-exchange.github.io/docs/v5/demo)
- Live key: [Bybit API key guide](https://www.bybit.com/en/help-center/article/How-to-create-your-API-key)

---

## Step 2 — Create a Signal Bot

1. Go to **Signal Bots** → **Add Bot**
2. Select your Bybit exchange account
3. Choose the symbol (e.g., `ETHUSDT` for the ETH Momentum Breakout strategy)
4. Set your position size % and leverage
5. Click **Create**

GeekTrade will generate a unique **webhook secret** for this bot.

---

## Step 3 — Get the Webhook URL and Message

After creating the bot, click the **Webhook** icon on the bot card. You'll see:

**Webhook URL:**
```
https://geektrade.online/api/webhook/tradingview
```

**Alert Message (JSON):**
```json
{
  "action": "{{strategy.order.action}}",
  "position": "{{strategy.market_position}}",
  "symbol": "ETHUSDT",
  "secret": "your-unique-bot-secret"
}
```

**With Stop Loss + Take Profit (recommended):**
```json
{
  "action": "{{strategy.order.action}}",
  "position": "{{strategy.market_position}}",
  "symbol": "ETHUSDT",
  "secret": "your-unique-bot-secret",
  "stopLoss": 2,
  "takeProfit": 3.5,
  "trailingStopCallback": 2.5
}
```

| Parameter | Type | Description |
|---|---|---|
| `stopLoss` | number | Fixed stop loss % from entry (e.g., `2` = 2%) |
| `takeProfit` | number | Take profit % from entry (e.g., `3.5` = 3.5%) |
| `trailingStopActivation` | number | Activate trailing at this % profit (optional) |
| `trailingStopCallback` | number | Trail by this % from peak |

---

## Step 4 — Create the TradingView Alert

1. Open your strategy on the TradingView chart
2. Click the **Alert** button (or press `Alt + A`)
3. Set **Condition** to your strategy
4. Under **Notifications**, enable **Webhook URL** and paste the GeekTrade webhook URL
5. In the **Message** field, paste the JSON message from Step 3
6. Set **Frequency** to **Once Per Bar Close**
7. Click **Create**

> TradingView automatically replaces `{{strategy.order.action}}` and `{{strategy.market_position}}` with real values (buy/sell, long/short/flat) when the alert fires.

**TradingView docs:**
- [How to set up alerts](https://www.tradingview.com/support/solutions/43000595315-how-to-set-up-alerts/)
- [How to configure webhook alerts](https://www.tradingview.com/support/solutions/43000529348-how-to-configure-webhook-alerts/)

---

## Step 5 — Done!

From now on, every time the strategy fires a signal on TradingView, GeekTrade receives it and places the order on Bybit automatically. You can monitor positions, balance, and P&L directly in the GeekTrade dashboard.

---

## Tips

- **Start with Demo** — GeekTrade auto-detects Demo vs Live keys. Test your setup risk-free first.
- **Position sizing** — Use 5–15% of balance per trade. The preview calculator in GeekTrade shows the exact position value before you create the bot.
- **Multiple bots** — You can run the same strategy on different symbols simultaneously with separate bots.
- **Trailing stops** — For trend-following strategies like ETH Momentum Breakout, include `trailingStopCallback` in your message to let winners run.

---

## Support

Join our Telegram community for live help and strategy discussion:  
**[t.me/+\_Dsw8IQw5LpkZWNl](https://t.me/+_Dsw8IQw5LpkZWNl)**
