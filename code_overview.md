# Forex Gold Trading Bot – Code Overview

This project is an **algorithmic trading bot** for Forex, focused on the **Gold (XAU/USD)** commodity. It was developed in **Python** using the **MetaTrader 5 (MT5) API** and tested on an **Exness demo account**.

The full trading logic is not shared for security reasons, but here’s an explanation of the major components:



## 1. **Libraries & Settings**

* Imported required libraries:

  * `MetaTrader5` for trading actions.
  * `pandas` for handling market data.
  * `json`, `csv`, `os` for saving trade logs & counters.
  * `datetime` and `time` for scheduling.
* Configured key parameters:

  * Symbol: **XAUUSD**
  * Lot size: `0.01`
  * Dollar-based stop-loss (SL) and take-profit (TP): `$1 each`
  * Cooldown between trades: `15 bars`



## 2. **Safety Features**

* **Stop-Loss Counter** → Tracks how many SL trades happened in a day and stops trading after a limit.
* **Exit Handler** → Gracefully shuts down the bot if stopped manually (Ctrl+C).
* **Logging System** → Saves every trade in a CSV file for record-keeping.



## 3. **MT5 Initialization**

* Connects to the MT5 terminal using the installed path.
* Selects the Gold symbol (`XAUUSD`) for trading.
* Ensures bot won’t start if initialization fails.



## 4. **Trading Strategy (Breakout Strategy)**

* Fetches last 100 candlesticks (`M5 timeframe`).
* Finds the **highest high** of previous bars.
* If the **current price breaks above** that high → places a **BUY order**.
* Uses cooldown to avoid multiple trades too quickly.

*(Note: Core strategy conditions are simplified here and exact code is hidden for security.)*



## 5. **Order Execution**

* Sends a buy order to MT5.
* If successful, stores trade details:

  * Entry price
  * Volume
  * Order ID
  * Entry time



## 6. **Monitoring Open Trade**

* Continuously checks the current price.
* If profit reaches `$1` → closes trade with TP.
* If loss reaches `$1` → closes trade with SL.



## 7. **Closing Trade**

* Sends a closing order for the active position.
* Retrieves **real PnL** from MT5 trade history.
* Logs trade results (WIN/LOSS, prices, PnL) in a CSV file.
* Updates stop-loss counter if trade closed at SL.



## 8. **Main Loop**

* Bot runs in an infinite loop:

  1. If no active trade → check for breakout entry.
  2. If a trade is active → monitor TP/SL exit.
* Runs every **30 seconds**.
* Stops gracefully on errors or manual interrupt.



## 🔒 Security Note

For security and compliance reasons, the **full executable code is not shared** in this repository.
Instead, only a **structural overview** and non-sensitive snippets are provided.
