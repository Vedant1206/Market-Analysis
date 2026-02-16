## Table of Contents
1. [System Overview](#1-system-overview)
2. [Complete Data Flow](#2-Technical-Indicators)
3. [Script-by-Script Guide](#3-AWS-Architecture)



## 1. System Overview

The project has four distinct phases:
- ![lucid](https://lucid.app/lucidchart/1ba4311f-fd12-43e9-b0f0-c60906e5d9dc/edit?viewport_loc=-2002%2C27%2C1790%2C1361%2C0_0&invitationId=inv_d9fd98f4-d70c-4d2f-94af-185d5c0fe902)

```
┌────────────────────────────────┐
│  PHASE 1: SETUP (run once)     │
├────────────────────────────────┤
│  Download 10 years of prices   │
│  Calculate 8 technical features│
│  Train 2 Random Forest models  │
│  Validate on historical data   │
└────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────┐
│  PHASE 2: DAILY OPERATION (automated)       │
├─────────────────────────────────────────────┤
│  Run at 4:05 PM EST (after market close)    │
│  Download latest prices                     │
│  Calculate features for all stocks          │
│  Run predictions, cache in database         │
│  Fetch news articles                        │
└─────────────────────────────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│       PHASE 3: USER INTERFACE         │
├───────────────────────────────────────┤
│  Web/Mob UI (instant load from cache) │
│  CLI for paper trading                │
└───────────────────────────────────────┘
                │
                ▼
┌───────────────────────────────────────┐
│       PHASE 4: AD-HOC / OPTIONAL      │
├───────────────────────────────────────┤
│  Predict any ticker (not in DB)       │
│  Hybrid: technical + news sentiment   │
│  Batch predict (terminal output)      │
└───────────────────────────────────────┘
```

---

## 2. Technical Indicators


| Indicator | What It Measures | Good for BUY when... |
|-----------|-----------------|---------------------|
| MA₂₀ | Short-term trend | Price above MA₂₀ |
| MA₂₀₀ | Long-term trend | Price above MA₂₀₀ |
| RSI | Momentum (0-100) | RSI < 30 (oversold) |
| Volatility | Price swings | Low volatility |
| Volume Trend | Trading activity | High volume on up days |
| ROC (10d) | Recent momentum | Positive ROC |
| MACD | Trend strength | MACD > 0 |
| MACD Signal | Trend confirmation | MACD > Signal line |


## 3. AWS Architecture
