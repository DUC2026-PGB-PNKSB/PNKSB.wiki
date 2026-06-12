# 📚 Smart-stock-bot User Guide

Welcome to the official User Guide for the **Smart-stock-bot**. This guide will walk you through how to connect with our bot, interact with it seamlessly, and understand how the system processes your requests.

---

🚀 1. Getting Started

To begin interacting with the Smart-stock-bot, follow these simple steps:
1. Open your Telegram app and search for `@Smart_stock_bot` (or click on the provided bot link).
2. Press the **Start** button at the bottom of the chat, or manually type and send the `/start` command.
3. The bot will welcome you and present a quick overview of available features.

---

🛠️ 2. Available Commands Guide

The bot operates primarily on standard commands. Use the table below as a quick reference:

| Command | Description | Example Usage |
| :--- | :--- | :--- |
| `/start` | Initializes the bot, registers your User ID, and sends a welcome message. | `/start` |
| `/help` | Displays a detailed list of all available commands and troubleshooting tips. | `/help` |
| `/price [ticker]` | Fetches and displays the real-time or latest closing market price of a stock. | `/price AAPL` or `/price TSLA` |
| `/alert [ticker] [price]` | Sets a personalized trigger. The bot notifies you when the stock hits this target. | `/alert NVDA 120` |
| `/watchlist` | Retrieves and displays all stock tickers currently saved under your profile. | `/watchlist` |

---

🔄 3. Multi-Step Interactive Flows

The Smart-stock-bot is designed to handle smooth, conversational multi-step interactions. Here is an example of how the bot guides you step-by-step when configuring a price alert:
> 💡 **Behind the Scenes:** During this interactive flow, the system maps your responses directly to dedicated logic branches on the backend and updates your session state fields in the database in real-time.

---

⚠️ 4. Runtime Integrity & Error Handling

To ensure a continuous and stable experience, the bot is equipped with a **Graceful Rollback** mechanism. If bad input is detected, the system will reject the action safely without crashing or locking up your workflow:

🔍 Case 1: Invalid Stock Ticker
* **What happens:** If you request a price or set an alert for a non-existent stock ticker (e.g., `/price INVALIDTEXT`), the bot will validate this against our financial API.
* **System Response:** Instead of freezing, the bot will safely abort the operation and reply: 
  * ❌ *"Error: The ticker 'INVALIDTEXT' could not be found. Please check the spelling and try again."*

 🔢 Case 2: Incorrect Data Types
* **What happens:** If you enter text where a numeric value is strictly required (e.g., setting a price target to an alphabetical word like `/alert AAPL abc`).
* **System Response:** The database state machine flags the error, discards the bad input (rolls back the state), and prompts you nicely:
  * ❌ *"Error: Please enter a valid number for the price target."*