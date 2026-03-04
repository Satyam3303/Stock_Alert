# 📈 NSE Intraday Stock Prediction Bot

An automated intraday trading signal bot for NSE/BSE stocks built with **n8n**, powered by **Groq AI (LLaMA 3.3 70B)**, real-time data from **Yahoo Finance**, and instant alerts via **Telegram** — completely free to run.

---

## 🚀 Features

- 📡 Live NSE stock data via Yahoo Finance API (no API key needed)
- 🤖 AI-powered BUY/SELL/HOLD signals using Groq LLaMA 3.3 70B
- 📊 Full technical analysis — RSI, MACD, EMA, VWAP, Bollinger Bands, ATR
- 📱 Instant Telegram alerts with price targets and stop losses
- ⏱️ Runs automatically every 5 minutes during market hours
- 💰 100% free — no paid APIs required
- 🇮🇳 Optimized for NSE/BSE Indian markets

---

## 🛠️ Tech Stack

| Component | Service | Cost |
|-----------|---------|------|
| Workflow Engine | n8n (self-hosted) | Free |
| Stock Data | Yahoo Finance API | Free |
| AI Predictions | Groq LLaMA 3.3 70B | Free (14,400 req/day) |
| Notifications | Telegram Bot API | Free |
| OS | Windows 11 | — |

---

## 📊 Stocks Monitored (Top 15 NSE)

| # | Stock | Symbol |
|---|-------|--------|
| 1 | Reliance Industries | RELIANCE.NS |
| 2 | Tata Consultancy Services | TCS.NS |
| 3 | HDFC Bank | HDFCBANK.NS |
| 4 | Infosys | INFY.NS |
| 5 | ICICI Bank | ICICIBANK.NS |
| 6 | State Bank of India | SBIN.NS |
| 7 | Axis Bank | AXISBANK.NS |
| 8 | Kotak Mahindra Bank | KOTAKBANK.NS |
| 9 | Larsen & Toubro | LT.NS |
| 10 | Bajaj Finance | BAJFINANCE.NS |
| 11 | Wipro | WIPRO.NS |
| 12 | Tata Motors | TATAMOTORS.NS |
| 13 | Adani Ports | ADANIPORTS.NS |
| 14 | Maruti Suzuki | MARUTI.NS |
| 15 | Asian Paints | ASIANPAINT.NS |

---

## 📐 Technical Indicators

| Indicator | Period | Signal |
|-----------|--------|--------|
| RSI | 14 | < 35 Oversold / > 65 Overbought |
| MACD | 12, 26, 9 | Histogram crossover |
| EMA | 9, 21, 50 | Golden/Death cross |
| VWAP | Intraday | Price above/below |
| Bollinger Bands | 20, 2σ | Breakout detection |
| ATR | 14 | Dynamic stop-loss sizing |
| Volume Ratio | 20-period avg | Momentum confirmation |

---

## 🏗️ Workflow Architecture

```
Every 5 Minutes (Cron)
        │
        ▼
┌─────────────────────────────────────┐
│  15x HTTP Requests → Yahoo Finance  │
│  RELIANCE.NS, TCS.NS, HDFC.NS ...   │
└─────────────────────────────────────┘
        │
        ▼
  Merge Stock Data (Append)
        │
        ▼
  Normalize OHLCV Data
        │
        ├──────────────────────────────┐
        ▼                              │
  Calculate Indicators           (original data)
        │                              │
        ▼                              │
  Groq AI Prediction                   │
  (LLaMA 3.3 70B)                      │
        │                              │
        ▼                              │
  Parse Groq Response                  │
        │                              │
        ▼                              ▼
     Merge (Combine By Position) ◄─────┘
        │
        ▼
  Confidence >= 70%?
        │
     ┌──┴──┐
   TRUE   FALSE
     │      │
     ▼      ▼
 Format   (skip)
 Message
     │
     ▼
 Send Telegram Alert
```

---

## ⚙️ Prerequisites

- Windows 11
- Node.js LTS ([nodejs.org](https://nodejs.org))
- n8n installed globally
- Telegram account
- Groq account (free)

---

## 📦 Installation

### 1. Install n8n
```bash
npm install -g n8n
n8n start
```
Open **http://localhost:5678** in your browser.

### 2. Create Telegram Bot
1. Open Telegram → search **@BotFather**
2. Send `/newbot` and follow the steps
3. Copy your **BOT_TOKEN**
4. Search **@userinfobot** → send `/start` → copy your **Chat ID**

### 3. Get Groq API Key
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up → **API Keys** → **Create API Key**
3. Copy the key (starts with `gsk_...`)

### 4. Add Credentials in n8n
Go to **Settings → Credentials** and add:

| Credential | Type | Value |
|------------|------|-------|
| Telegram account | Telegram API | Your BOT_TOKEN |
| GroqAPI | Header Auth | `Bearer gsk_your_key` |

### 5. Import Workflow
1. In n8n → **Workflows → Import**
2. Upload `n8n-stock-v3.json`
3. Connect credentials to nodes
4. Replace `YOUR_TELEGRAM_CHAT_ID` with your Chat ID
5. Replace `YOUR_GROQ_KEY` with your Groq API key

### 6. Activate
Click **Publish** → toggle workflow **Active** → done! ✅

---

## ⏰ Schedule

The bot runs every **5 minutes** automatically.

Market hours: **9:00 AM – 3:30 PM IST, Monday – Friday**

To restrict to market hours only, add an IF node after the cron trigger:
```javascript
// Condition: only run during market hours
const now = new Date();
const ist = new Date(now.toLocaleString('en-US', {timeZone: 'Asia/Kolkata'}));
const hours = ist.getHours();
const minutes = ist.getMinutes();
const day = ist.getDay();
const isWeekday = day >= 1 && day <= 5;
const isMarketHours = (hours > 9 || (hours === 9 && minutes >= 0)) && 
                      (hours < 15 || (hours === 15 && minutes <= 30));
return isWeekday && isMarketHours;
```

---

## 📊 Daily API Usage (15 stocks)

| Service | Calls/Day | Free Limit | Usage |
|---------|-----------|------------|-------|
| Yahoo Finance | ~1,170 | Unlimited | ✅ Safe |
| Groq LLaMA | ~1,170 | 14,400/day | ✅ Safe |
| Telegram | ~585 | Unlimited | ✅ Safe |

---

## ⚠️ Disclaimer

> This bot is for **educational purposes only**. The signals generated are based on technical analysis and AI predictions and should **not** be considered financial advice. Always do your own research and apply proper risk management before making any trading decisions. The authors are not responsible for any financial losses incurred from using this tool.

---

## 🔧 Troubleshooting

| Issue | Fix |
|-------|-----|
| Workflow import error | Build manually node by node |
| Yahoo Finance returns empty | Market may be closed, test during market hours |
| Groq quota exceeded | Reduce stocks or increase cron interval |
| Telegram not receiving | Check Chat ID and Bot Token |
| Symbol shows UNKNOWN | Ensure Merge node is set to "Merge By Position" |
| All signals are HOLD | Confidence threshold too high, lower to 60% |

---

## 📁 File Structure

```
├── NSE_Stock_Prediction_Bot.json.json              # n8n workflow (import this)
├── n8n-stock-trading-workflow-v2.html  # Visual architecture diagram
└── README.md                      # This file
```

---

*Built with ❤️ using n8n · Groq · Yahoo Finance · Telegram*