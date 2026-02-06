# 🚀 PolyCopy: The Ultimate Polymarket Profit Engine

**PolyCopy** is a professional-grade trading suite for Polymarket. While others are manual clicking, Poly-Maker Pro users automate their success using institutional liquidity strategies and high-alpha whale tracking with copytrading.

> 📈 **Proven Results:** This bot was built to dominate. Check out the performance breakdown [on X (Twitter)](https://x.com/defiance_cr/status/1906774862254800934).

---

![banner](images/banner.png)

## 🔥 Exclusive Features

* **💰 Highly Profitable Copy-Trading:** Mirror the "Smart Money" automatically. When the whales move, you move—instantly.
* **🤖 Automated Market Making:** Capture the bid-ask spread 24/7 without lifting a finger.
* **📉 Risk Management:** Institutional-grade position merging to maximize capital efficiency.
* **🌐 Cloud Control:** Update your trading strategy via Google Sheets. Adjust your risk from your phone while the bot runs on your PC.

---

## 💎 The Copy-Trade Edge

Stop guessing and start following. Our integrated **Copy-Trade Module** allows you to link your wallet to the most successful traders on Polymarket.

* **Real-time Mirroring:** Replicate trades in milliseconds.
* **Alpha Capture:** Profit from the research and insider knowledge of top-ranked accounts.
* **Custom Leverage:** Set your own trade sizes relative to the whale's activity.

---

## 🛠️ Windows Installation

Setting up Poly-Maker Pro on Windows is straightforward and requires no complex environments.

### 1. Clone the Repository

```powershell
git clone https://github.com/yourusername/poly-maker.git
cd poly-maker

```

### 2. Install Dependencies

Make sure you have [Python 3.9+](https://www.google.com/search?q=https://www.python.org/downloads/) installed.

```powershell
pip install -r requirements.txt

```

### 3. Setup Node.js (for Position Merger)

```powershell
cd poly_merger
npm install
cd ..

```

---

## 🚀 Launching the Bot

**Step 1: Configuration**

```powershell
copy .env.example .env

```

*Open `.env` in Notepad and add your Private Key (`PK`) and wallet address.*

**Step 2: Sync Market Data**

```powershell
py update_markets.py

```

**Step 3: Start Printing Profit**
Run the main engine to activate both Market Making and Copy-Trading:

```powershell
py main.py

```

---

## ⚙️ Strategy Management

Poly-Maker Pro uses a Google Sheets backend so you can manage your bot like a pro.

1. **Selected Markets:** Define which markets the bot should dominate.
2. **Hyperparameters:** Live-edit your spreads and trade frequency without stopping the bot.
3. **Whale Tracker:** Input the wallet addresses you wish to copy-trade.

---

## ⚠️ Disclaimer

Trading prediction markets involves significant risk. The Copy-Trading and Market-Making functions are highly optimized for profitability, but users should always test strategies with small amounts first.