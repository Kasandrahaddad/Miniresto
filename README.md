# 🍔 Miniresto

A small end-to-end restaurant ordering system: customers chat with **Mino**, an AI-powered Telegram assistant, browse a menu, place orders by text or voice (Arabic + English), and the kitchen sees live orders on a dashboard with auto-notifications back to the customer.

## ✨ Features

- **Customer menu** (`index.html`) — browse burgers, pizzas, pastas, drinks; customize items; build a cart; submit the order to Telegram.
- **Telegram bot — Mino** — multilingual AI assistant (Arabic & English) that handles voice messages, location sharing, full order flow, and customer support.
- **Kitchen dashboard** (`miniresto-kitchen.html`) — live view of incoming orders, mark items as cooking or done, auto-notify customers.
- **n8n automation** — five workflows handle the AI agent, database queries, and Telegram notifications.
- **PostgreSQL** — stores orders and customer chat IDs.

## 🏗️ Architecture

```
Customer ──┬─▶ Telegram (text / voice / location)
           │            │
           │            ▼
           │       Mino AI Agent (n8n)
           │            │
           └─▶ Menu website (index.html)
                        │
                        ▼
                  PostgreSQL ◀─── Kitchen dashboard
                                  (miniresto-kitchen.html)
                        │
                        ▼
                  Telegram Bot ──▶ Customer (status updates)
```

## 📁 Project structure

```
miniresto/
├── index.html                        # Customer-facing menu
├── miniresto-kitchen.html            # Kitchen dashboard
├── n8n-workflows/                    # Importable n8n workflows
│   ├── Miniresto-Main-Bot.json       # Mino AI agent (main bot)
│   ├── Kitchen_-_Get_Orders.json
│   ├── Kitchen_-_Mark_Done.json
│   ├── Kitchen_-_Notify_Cooking.json
│   └── Kitchen_-_Notify_Done.json
├── .env.example
├── .gitignore
└── README.md
```

## 🚀 Setup

### 1. Prerequisites

- An [n8n](https://n8n.io) instance (self-hosted or cloud)
- A PostgreSQL database
- An OpenAI API key (for the Mino agent)
- A Telegram bot — create one via [@BotFather](https://t.me/BotFather)

### 2. Database

Create the `orders` table:

```sql
CREATE TABLE orders (
  id            SERIAL PRIMARY KEY,
  customer_name TEXT NOT NULL,
  chat_id       TEXT NOT NULL,
  item          TEXT,
  quantity      INTEGER,
  order_type    TEXT,
  address       TEXT,
  phone         TEXT,
  total_price   NUMERIC,
  status        TEXT DEFAULT 'new',
  created_at    TIMESTAMP DEFAULT NOW()
);
```

### 3. Import n8n workflows

In n8n, go to **Workflows → Import from File** and import each JSON file from `n8n-workflows/`. For every imported workflow:

- Open each Postgres node and connect your **Postgres credential**.
- Open each Telegram node and connect your **Telegram bot credential**.
- For `Miniresto-Main-Bot.json`, also connect your **OpenAI credential** (used by the AI Agent node).
- Replace placeholders in the workflow (see step 4 below).
- Save and activate.

### 4. Replace placeholders

The shared workflows contain placeholders you must replace with your own values:

| Placeholder | Replace with |
|-------------|--------------|
| `YOUR_TELEGRAM_BOT_TOKEN` | The bot token you got from @BotFather |
| `YOUR-USERNAME.github.io/YOUR-REPO` | Your GitHub Pages URL where you host the menu |
| `YOUR_BOT_USERNAME` | Your bot's username (without @) |
| `REPLACE_WITH_YOUR_CREDENTIAL_ID` | Auto-handled when you reconnect credentials in n8n |

### 5. Configure the frontend

**`index.html`:**
```js
const BOT_USERNAME = 'YourBotUsername';
const ORDER_WEBHOOK_URL = 'https://your-n8n-domain.com/webhook/miniresto-order';
```

**`miniresto-kitchen.html`:**
```js
const N8N_BASE_URL = 'https://your-n8n-domain.com';
```

### 6. Run

Open `index.html` in a browser (or host it on GitHub Pages) for the customer menu. Open `miniresto-kitchen.html` for the kitchen dashboard.

## 🔒 Security notes

> ⚠️ **Important:** All credentials, API keys, and bot tokens have been removed from this repository. **Never commit real tokens to git.** If you accidentally do, revoke them immediately:
> - **Telegram bot:** message [@BotFather](https://t.me/BotFather) → `/revoke` → select bot
> - **OpenAI:** dashboard → API keys → revoke
> - **Database:** rotate the password

The `.gitignore` is set up to block `.env` files, but you should always double-check before pushing changes that include workflow JSONs or HTML files.

## 📜 License

MIT — feel free to fork, adapt, and learn from it.
