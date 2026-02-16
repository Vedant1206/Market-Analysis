## Table of Contents
1. [System Overview](#1-system-overview)
2. [Complete Data Flow](#2-complete-data-flow)
3. [Script-by-Script Guide](#3-script-by-script-guide)


## 1. System Overview

The project has four distinct phases:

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

