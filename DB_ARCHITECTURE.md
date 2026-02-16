
## 📊 **Table Purposes & Connections**

### **1. daily_prices** - Historical Training Data
- **Purpose:** Stores 10+ years of historical OHLCV data used to **train the ML models**
- **Used by:** `step1_train.py`, `train_strategy_b.py` during model training
- **NOT updated daily** - this is static training data

### **2. daily_signals** - S&P 100 + Custom Stocks (Updated Daily)
- **Purpose:** Stores current predictions for tracked stocks
- **Updated by:** Workflow `02_daily_signals.yml` (6:00 AM/PM)
- **Displayed on:** `1_Full_Market_Scan.py` page
- **Sentiment:** We **compute sentiment ourselves** using news headlines from `ticker_news` table (not fetched from external API)

### **3. discover_signals** - Trending Stocks (Updated Daily)
- **Purpose:** Stores predictions for trending/discovered stocks outside S&P 100
- **Updated by:** Workflow `03_discover_signals.yml` (6:05 AM/PM)
- **Displayed on:** `3_Discover_Market.py` page
- **Cleared daily** - fresh stocks discovered each run

### **4. ticker_news** - News Articles
- **Purpose:** Stores news headlines fetched from yfinance
- **Used by:** `compute_sentiment.py` to calculate sentiment scores
- **Feeds into:** Both `daily_signals` and `discover_signals` sentiment columns
- **7-day retention** - old news auto-deleted

---
# Fields:
## 📊 **1. daily_signals** (Main tracking table - S&P 100 + custom stocks)

| Column | Type | Description |
|--------|------|-------------|
| `ticker` | TEXT | Stock symbol (e.g., AAPL, MSFT) - **PRIMARY KEY** |
| `date` | DATE | Date when signal was generated |
| `price` | REAL | Current stock price |
| `signal` | TEXT | Trading signal: **BUY**, **SELL**, or **HOLD** |
| `strength` | TEXT | Signal strength: **STRONG** (both models agree), **MEDIUM** (one model), **DISAGREE** (models conflict) |
| `avg_conf` | REAL | Average confidence score (0-100%) from both models |
| `pred_1d` | TEXT | 1-day prediction: **UP** or **DOWN** |
| `conf_1d` | REAL | Confidence for 1-day prediction (0-100%) |
| `pred_5d` | TEXT | 5-day prediction: **UP** or **DOWN** |
| `conf_5d` | REAL | Confidence for 5-day prediction (0-100%) |
| `rsi` | REAL | Relative Strength Index (14-period). <30 = oversold, >70 = overbought |
| `ma_20` | REAL | 20-day moving average price |
| `ma_200` | REAL | 200-day moving average price |
| `volatility` | REAL | Price volatility (standard deviation of returns) |
| `volume_trend` | REAL | Volume trend multiplier (>1 = above average volume) |
| `roc_10` | REAL | Rate of Change over 10 days (% price change) |
| `macd` | REAL | MACD indicator value |
| `macd_signal` | REAL | MACD signal line value |
| `company_name` | TEXT | Full company name |
| `sentiment_label` | TEXT | News sentiment: **VERY POSITIVE**, **POSITIVE**, **NEUTRAL**, **NEGATIVE**, **VERY NEGATIVE**, **NO NEWS** |
| `sentiment_score` | REAL | Sentiment score (-1 to +1) |
| `sentiment_emoji` | TEXT | Visual indicator: 🟢🟢, 🟢, ⚪, 🔴, 🔴🔴 |
| `red_flags` | TEXT | Comma-separated red flags (lawsuit, fraud, investigation, etc.) |
| `updated_at` | TIMESTAMP | When this record was last updated |

---

## 🔍 **2. discover_signals** (Trending/discovered stocks outside S&P 100)

| Column | Type | Description |
|--------|------|-------------|
| *(Same columns as daily_signals)* | | |
| `category` | TEXT | Discovery category: **most_active**, **gainers**, **losers**, **growth_tech** |

---

## 📰 **3. ticker_news** (News articles for all stocks)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `ticker` | TEXT | Stock symbol this news is about |
| `headline` | TEXT | News article headline |
| `summary` | TEXT | Article summary/snippet |
| `source` | TEXT | News source (Yahoo Finance, Reuters, Motley Fool, etc.) |
| `url` | TEXT | Link to full article |
| `published_date` | TEXT | When article was published (ISO format) |
| `fetched_date` | TEXT | When we fetched this article |

**Note:** Articles older than 7 days are automatically deleted.

---

## 📈 **4. model_accuracy_tracker** (Tracks prediction accuracy)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `prediction_date` | DATE | When the prediction was made |
| `ticker` | TEXT | Stock symbol |
| `predicted_direction` | TEXT | What we predicted: **UP** or **DOWN** |
| `signal_strength` | TEXT | Signal strength at prediction time |
| `confidence` | REAL | Model confidence at prediction time |
| `rsi` | REAL | RSI value at prediction time |
| `sentiment` | REAL | Sentiment score at prediction time |
| `entry_price` | REAL | Stock price when prediction was made |
| `check_date` | DATE | When we checked the outcome (5 days later) |
| `actual_price` | REAL | Stock price at check time |
| `actual_direction` | TEXT | What actually happened: **UP** or **DOWN** |
| `was_correct` | BOOLEAN | Did our prediction match reality? |
| `price_change_pct` | REAL | Actual percentage price change |
| `status` | TEXT | **PENDING** (waiting to check) or **CHECKED** |
| `created_at` | TIMESTAMP | When this record was created |

---

## 💡 **5. daily_recommendations** (Top daily stock picks)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `recommendation_date` | TEXT | Date of recommendation |
| `ticker` | TEXT | Stock symbol |
| `company_name` | TEXT | Full company name |
| `sector` | TEXT | Stock sector (Technology, Healthcare, etc.) |
| `price_at_rec` | REAL | Price when recommended |
| `rsi` | REAL | RSI at recommendation time |
| `confidence` | REAL | Model confidence |
| `sentiment_score` | REAL | News sentiment score |
| `sentiment_label` | TEXT | Sentiment category |
| `predicted_direction` | TEXT | Predicted direction: **UP** or **DOWN** |
| `signal_strength` | TEXT | Signal strength |
| `top_headline` | TEXT | Most relevant news headline |
| `news_source` | TEXT | Source of top headline |
| `outcome_checked` | INTEGER | 0 = not yet checked, 1 = checked |
| `outcome_date` | TEXT | When outcome was verified |
| `outcome_price` | REAL | Price at outcome check |
| `price_change_pct` | REAL | Actual price change % |
| `was_correct` | INTEGER | 1 = correct, 0 = wrong |
| `created_at` | TEXT | When recommendation was created |

---

## 📉 **6. daily_prices** (Historical price data)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `ticker` | TEXT | Stock symbol |
| `date` | DATE | Trading date |
| `open` | REAL | Opening price |
| `high` | REAL | Highest price of the day |
| `low` | REAL | Lowest price of the day |
| `close` | REAL | Closing price |
| `volume` | INTEGER | Number of shares traded |

---

## 📊 **7. technical_features** (Pre-computed technical indicators)

| Column | Type | Description |
|--------|------|-------------|
| `ticker` | TEXT | Stock symbol |
| `date` | TIMESTAMP | Date of calculation |
| `ma_20` | REAL | 20-day moving average |
| `ma_200` | REAL | 200-day moving average |
| `rsi` | REAL | Relative Strength Index (14-period) |
| `volatility` | REAL | Price volatility |
| `volume_trend` | REAL | Volume trend multiplier |
| `roc_10` | REAL | 10-day rate of change |
| `macd` | REAL | MACD indicator |
| `macd_signal` | REAL | MACD signal line |

---

## 📋 **8. sentiment_data** (Historical sentiment data)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `ticker` | TEXT | Stock symbol |
| `date` | DATE | Date of sentiment calculation |
| `news_sentiment` | REAL | Aggregated news sentiment score |
| `news_count` | INTEGER | Number of news articles analyzed |
| `sentiment_volatility` | REAL | How much sentiment varied |

---

## 🎯 **9. predictions** (Historical predictions log)

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Auto-increment ID |
| `ticker` | TEXT | Stock symbol |
| `prediction_date` | DATE | When prediction was made |
| `predicted_direction` | TEXT | **UP** or **DOWN** |
| `confidence` | REAL | Model confidence |
| `model_version` | TEXT | Which model version made this prediction |
| `actual_result` | TEXT | What actually happened |

Here's a complete breakdown of all tables and columns in your database:


