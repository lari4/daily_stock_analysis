# Agent Pipelines Documentation

> Complete documentation of all agent workflows and data pipelines in the A-Share Stock Analysis System

## Table of Contents

1. [Stock Analysis Pipeline](#1-stock-analysis-pipeline)
2. [Market Review Pipeline](#2-market-review-pipeline)
3. [Complete System Pipeline](#3-complete-system-pipeline)
4. [Data Flow Summary](#4-data-flow-summary)

---

## Overview

This system implements a multi-stage analysis pipeline that:
1. Fetches data from multiple sources (APIs, databases)
2. Pre-processes data using rule-based analyzers
3. Gathers intelligence via search engines
4. Generates AI-powered analysis reports
5. Delivers notifications via multiple channels

### Key Components

| Component | File | Purpose |
|-----------|------|---------|
| `StockAnalysisPipeline` | `main.py` | Main orchestrator |
| `GeminiAnalyzer` | `analyzer.py` | AI analysis engine |
| `StockTrendAnalyzer` | `stock_analyzer.py` | Rule-based trend analyzer |
| `MarketAnalyzer` | `market_analyzer.py` | Market review generator |
| `SearchService` | `search_service.py` | News intelligence gathering |
| `DataFetcherManager` | `data_provider/` | Multi-source data fetching |
| `NotificationService` | `notification.py` | Multi-channel notifications |

---

## 1. Stock Analysis Pipeline

### Overview

The Stock Analysis Pipeline processes individual stocks through multiple stages, combining technical analysis, real-time data, chip distribution, trend analysis, and news intelligence to generate AI-powered decision dashboards.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         STOCK ANALYSIS PIPELINE                              │
│                     (Single Stock Processing Flow)                           │
└─────────────────────────────────────────────────────────────────────────────┘

    [Stock Code]
         │
         ▼
┌─────────────────┐
│  STAGE 1: DATA  │
│    FETCHING     │
└────────┬────────┘
         │
         ├────────────────────┬────────────────────┬─────────────────────┐
         ▼                    ▼                    ▼                     ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Historical    │  │   Real-time     │  │      Chip       │  │     News        │
│   OHLCV Data    │  │     Quote       │  │  Distribution   │  │   Intelligence  │
│                 │  │                 │  │                 │  │                 │
│ DataFetcher     │  │ AkshareFetcher  │  │ AkshareFetcher  │  │ SearchService   │
│ Manager         │  │ .get_realtime   │  │ .get_chip       │  │ .search_compre- │
│ .get_daily_data │  │ _quote()        │  │ _distribution() │  │ hensive_intel() │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │                     │
         │  ┌─────────────────┼────────────────────┼─────────────────────┘
         │  │                 │                    │
         ▼  ▼                 ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   Save to DB    │  │  Realtime Data: │  │   Chip Data:    │
│   + Calculate   │  │  - price        │  │  - profit_ratio │
│   MA5/10/20     │  │  - volume_ratio │  │  - avg_cost     │
│                 │  │  - turnover_rate│  │  - concentration│
│  storage.py     │  │  - pe/pb_ratio  │  │                 │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └──────────┬─────────┴────────────────────┘
                    │
                    ▼
         ┌─────────────────┐
         │  STAGE 2: PRE-  │
         │   PROCESSING    │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │       StockTrendAnalyzer            │
         │         (stock_analyzer.py)         │
         │                                     │
         │  Inputs:                            │
         │  - Historical OHLCV DataFrame       │
         │                                     │
         │  Computations:                      │
         │  - MA alignment check               │
         │  - Bias rate calculation            │
         │  - Volume status analysis           │
         │  - Support/resistance levels        │
         │  - Buy signal scoring               │
         │                                     │
         │  Outputs:                           │
         │  - trend_status (Enum)              │
         │  - ma_alignment (str)               │
         │  - bias_ma5/10/20 (float)           │
         │  - volume_status (Enum)             │
         │  - buy_signal (Enum)                │
         │  - signal_score (0-100)             │
         │  - signal_reasons (list)            │
         │  - risk_factors (list)              │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 3:       │
         │  CONTEXT BUILD  │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │        _enhance_context()           │
         │            (main.py)                │
         │                                     │
         │  Merges all data sources:           │
         │  {                                  │
         │    'code': '600519',                │
         │    'stock_name': 'Kweichow Moutai', │
         │    'date': '2026-01-12',            │
         │    'today': {OHLCV + MAs},          │
         │    'realtime': {quote data},        │
         │    'chip': {distribution data},     │
         │    'trend_analysis': {analyzer      │
         │                       results},     │
         │    'raw_data': [historical rows]    │
         │  }                                  │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 4:       │
         │  PROMPT BUILD   │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │        _format_prompt()             │
         │          (analyzer.py)              │
         │                                     │
         │  Creates structured user prompt:    │
         │  - Stock basic info table           │
         │  - Technical data tables            │
         │  - Real-time enhanced data table    │
         │  - Chip distribution table          │
         │  - Trend analysis pre-judgment      │
         │  - News intelligence section        │
         │  - Analysis task requirements       │
         │                                     │
         │  See: PROMPTS_DOCUMENTATION.md #2   │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 5:       │
         │  AI ANALYSIS    │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │        GeminiAnalyzer.analyze()     │
         │            (analyzer.py)            │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │      SYSTEM PROMPT          │    │
         │  │   (PROMPTS_DOC.md #1)       │    │
         │  │                             │    │
         │  │  Trading philosophy rules:  │    │
         │  │  - MA5>MA10>MA20 required   │    │
         │  │  - Bias <5% or no buy       │    │
         │  │  - Risk check mandatory     │    │
         │  │                             │    │
         │  │  Output format: JSON        │    │
         │  │  Decision Dashboard         │    │
         │  └──────────────┬──────────────┘    │
         │                 │                   │
         │                 ▼                   │
         │  ┌─────────────────────────────┐    │
         │  │       USER PROMPT           │    │
         │  │   (from _format_prompt)     │    │
         │  │                             │    │
         │  │  All technical data +       │    │
         │  │  Real-time data +           │    │
         │  │  Chip data +                │    │
         │  │  Trend analysis +           │    │
         │  │  News intelligence          │    │
         │  └──────────────┬──────────────┘    │
         │                 │                   │
         │                 ▼                   │
         │  ┌─────────────────────────────┐    │
         │  │    Gemini / OpenAI API      │    │
         │  │                             │    │
         │  │  Model priority:            │    │
         │  │  1. gemini-3-flash-preview  │    │
         │  │  2. gemini-2.5-flash        │    │
         │  │  3. OpenAI compatible       │    │
         │  │                             │    │
         │  │  Retry: 5x with exp backoff │    │
         │  └──────────────┬──────────────┘    │
         │                 │                   │
         └─────────────────┼───────────────────┘
                          │
                          ▼
         ┌─────────────────────────────────────┐
         │           JSON Response             │
         │                                     │
         │  {                                  │
         │    "sentiment_score": 75,           │
         │    "trend_prediction": "Bullish",   │
         │    "operation_advice": "Buy",       │
         │    "dashboard": {                   │
         │      "core_conclusion": {...},      │
         │      "data_perspective": {...},     │
         │      "intelligence": {...},         │
         │      "battle_plan": {...}           │
         │    },                               │
         │    ...                              │
         │  }                                  │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 6:       │
         │  PARSE RESPONSE │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │       _parse_response()             │
         │          (analyzer.py)              │
         │                                     │
         │  - Extract JSON from response       │
         │  - Fix common JSON issues           │
         │  - Map to AnalysisResult dataclass  │
         │  - Fallback: text sentiment parse   │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │         AnalysisResult              │
         │                                     │
         │  Structured result object with:     │
         │  - sentiment_score: 0-100           │
         │  - trend_prediction: str            │
         │  - operation_advice: str            │
         │  - dashboard: dict                  │
         │  - analysis_summary: str            │
         │  - risk_warning: str                │
         │  - ... (20+ fields)                 │
         └─────────────────────────────────────┘
```

### Stage Details

#### Stage 1: Data Fetching

| Data Type | Source | Method | Output |
|-----------|--------|--------|--------|
| Historical OHLCV | Akshare/Tushare | `DataFetcherManager.get_daily_data()` | DataFrame |
| Real-time Quote | Akshare | `AkshareFetcher.get_realtime_quote()` | `RealtimeQuote` |
| Chip Distribution | Akshare | `AkshareFetcher.get_chip_distribution()` | `ChipDistribution` |
| News Intelligence | Tavily/SerpAPI | `SearchService.search_comprehensive_intel()` | Dict of `SearchResponse` |

#### Stage 2: Pre-Processing (StockTrendAnalyzer)

```
Input: DataFrame with OHLCV data
                │
                ▼
    ┌───────────────────────┐
    │  _calculate_mas()     │  Calculate MA5, MA10, MA20, MA60
    └───────────┬───────────┘
                │
                ▼
    ┌───────────────────────┐
    │  _analyze_trend()     │  Determine trend status (7 types)
    └───────────┬───────────┘
                │
                ▼
    ┌───────────────────────┐
    │  _calculate_bias()    │  Compute bias rates from MAs
    └───────────┬───────────┘
                │
                ▼
    ┌───────────────────────┐
    │  _analyze_volume()    │  Classify volume status (5 types)
    └───────────┬───────────┘
                │
                ▼
    ┌───────────────────────┐
    │  _analyze_support_    │  Find support/resistance levels
    │  resistance()         │
    └───────────┬───────────┘
                │
                ▼
    ┌───────────────────────┐
    │  _generate_signal()   │  Calculate signal score and
    │                       │  determine buy signal
    └───────────┬───────────┘
                │
                ▼
Output: TrendAnalysisResult
```

#### Stage 5: AI Analysis - Prompt Flow

```
┌────────────────────────────────────────────────────────────────┐
│                     AI REQUEST STRUCTURE                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SYSTEM PROMPT (constant, ~2000 tokens)                        │
│  ├─ Trading Philosophy                                          │
│  │   ├─ Conservative Entry Rules                                │
│  │   ├─ Trend Trading Rules                                     │
│  │   ├─ Efficiency Criteria                                     │
│  │   ├─ Buy Point Preferences                                   │
│  │   └─ Risk Check Points                                       │
│  │                                                              │
│  ├─ Output Format (JSON schema)                                 │
│  │   └─ Decision Dashboard structure                            │
│  │                                                              │
│  └─ Scoring Standards                                           │
│      ├─ 80-100: Strong Buy                                      │
│      ├─ 60-79: Buy                                              │
│      ├─ 40-59: Wait                                             │
│      └─ 0-39: Sell                                              │
│                                                                 │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  USER PROMPT (dynamic, ~1500-3000 tokens)                      │
│  ├─ Stock Basic Info                                            │
│  ├─ Technical Data (OHLCV, MAs)                                 │
│  ├─ Real-time Data (volume ratio, turnover, PE/PB)             │
│  ├─ Chip Distribution Data                                      │
│  ├─ Trend Analysis Pre-judgment                                 │
│  │   ├─ System signal + score                                   │
│  │   ├─ Buy reasons (list)                                      │
│  │   └─ Risk factors (list)                                     │
│  ├─ News Intelligence                                           │
│  │   ├─ Latest news                                             │
│  │   ├─ Risk check results                                      │
│  │   └─ Earnings outlook                                        │
│  └─ Analysis Task Requirements                                  │
│      └─ 5 key questions to answer                               │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### Error Handling

```
                    API Call
                       │
                       ▼
              ┌────────────────┐
              │  Try Request   │
              └───────┬────────┘
                      │
            ┌─────────┴─────────┐
            │                   │
         Success              Failure
            │                   │
            ▼                   ▼
      Return Response   ┌──────────────┐
                        │ Rate Limit?  │
                        └──────┬───────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
                   Yes                   No
                    │                     │
                    ▼                     ▼
            ┌───────────────┐     ┌───────────────┐
            │ Exp Backoff   │     │ Log Error     │
            │ (5, 10, 20s)  │     │ Try Fallback  │
            └───────┬───────┘     └───────┬───────┘
                    │                     │
                    ▼                     ▼
            ┌───────────────┐     ┌───────────────┐
            │ Retry (max 5) │     │ Switch Model  │
            └───────┬───────┘     │ or OpenAI     │
                    │             └───────┬───────┘
                    └─────────────────────┘
```

---

## 2. Market Review Pipeline

### Overview

The Market Review Pipeline generates daily A-share market review reports. It's simpler than the stock analysis pipeline since it deals with market-level data rather than individual stocks.

### Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MARKET REVIEW PIPELINE                               │
│                      (Daily Market Analysis Flow)                            │
└─────────────────────────────────────────────────────────────────────────────┘

         ┌─────────────────┐
         │   START:        │
         │   run_daily_    │
         │   review()      │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 1:       │
         │  GET OVERVIEW   │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │     get_market_overview()           │
         │        (market_analyzer.py)         │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │  _get_main_indices()        │    │
         │  │                             │    │
         │  │  Fetches from Akshare:      │    │
         │  │  - Shanghai Composite       │    │
         │  │  - Shenzhen Component       │    │
         │  │  - ChiNext Index            │    │
         │  │  - STAR 50                  │    │
         │  │  - SSE 50                   │    │
         │  │  - CSI 300                  │    │
         │  └─────────────────────────────┘    │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │  _get_market_statistics()   │    │
         │  │                             │    │
         │  │  Calculates:                │    │
         │  │  - Up count                 │    │
         │  │  - Down count               │    │
         │  │  - Flat count               │    │
         │  │  - Limit up count           │    │
         │  │  - Limit down count         │    │
         │  │  - Total turnover           │    │
         │  └─────────────────────────────┘    │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │  _get_sector_rankings()     │    │
         │  │                             │    │
         │  │  Gets:                      │    │
         │  │  - Top 5 gaining sectors    │    │
         │  │  - Top 5 losing sectors     │    │
         │  └─────────────────────────────┘    │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │  _get_north_flow()          │    │
         │  │                             │    │
         │  │  Gets:                      │    │
         │  │  - North-bound capital flow │    │
         │  └─────────────────────────────┘    │
         │                                     │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │            MarketOverview           │
         │                                     │
         │  {                                  │
         │    date: "2026-01-12",              │
         │    indices: [MarketIndex...],       │
         │    up_count: 2500,                  │
         │    down_count: 2100,                │
         │    flat_count: 100,                 │
         │    limit_up_count: 45,              │
         │    limit_down_count: 12,            │
         │    total_amount: 980.5,  # billion  │
         │    north_flow: 2.5,      # billion  │
         │    top_sectors: [...],              │
         │    bottom_sectors: [...]            │
         │  }                                  │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 2:       │
         │  SEARCH NEWS    │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │      search_market_news()           │
         │        (market_analyzer.py)         │
         │                                     │
         │  Search queries:                    │
         │  1. "A-share market review {month}" │
         │  2. "Stock market analysis today"   │
         │  3. "A-share hot sectors {month}"   │
         │                                     │
         │  Uses SearchService with:           │
         │  - stock_code = "market"            │
         │  - stock_name = "Market"            │
         │  - max_results = 3 per query        │
         │                                     │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │      List[SearchResult]             │
         │                                     │
         │  News items with:                   │
         │  - title                            │
         │  - snippet                          │
         │  - url                              │
         │  - source                           │
         │  - published_date                   │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 3:       │
         │  BUILD PROMPT   │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │      _build_review_prompt()         │
         │        (market_analyzer.py)         │
         │                                     │
         │  Constructs prompt with:            │
         │  - Date                             │
         │  - Index data (formatted)           │
         │  - Market statistics                │
         │  - Sector rankings                  │
         │  - News items                       │
         │  - Output format template           │
         │                                     │
         │  See: PROMPTS_DOCUMENTATION.md #3   │
         └────────┬────────────────────────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  STAGE 4:       │
         │  AI GENERATION  │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────────────────────────┐
         │     generate_market_review()        │
         │        (market_analyzer.py)         │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │   Check AI Availability     │    │
         │  └──────────────┬──────────────┘    │
         │                 │                   │
         │        ┌────────┴────────┐          │
         │        │                 │          │
         │     Available        Unavailable    │
         │        │                 │          │
         │        ▼                 ▼          │
         │  ┌──────────────┐  ┌──────────────┐ │
         │  │ Call Gemini/ │  │ Use template │ │
         │  │ OpenAI API   │  │ fallback     │ │
         │  │              │  │              │ │
         │  │ temperature: │  │ _generate_   │ │
         │  │ 0.7          │  │ template_    │ │
         │  │ max_tokens:  │  │ review()     │ │
         │  │ 2048         │  │              │ │
         │  └──────┬───────┘  └──────┬───────┘ │
         │         │                 │         │
         │         └────────┬────────┘         │
         │                  │                  │
         └──────────────────┼──────────────────┘
                           │
                           ▼
         ┌─────────────────────────────────────┐
         │        Markdown Report              │
         │                                     │
         │  ## 2026-01-12 Market Review        │
         │                                     │
         │  ### 1. Market Summary              │
         │  Today, the A-share market...       │
         │                                     │
         │  ### 2. Index Commentary            │
         │  The Shanghai Composite...          │
         │                                     │
         │  ### 3. Capital Flow Analysis       │
         │  North-bound capital showed...      │
         │                                     │
         │  ### 4. Hot Spot Analysis           │
         │  The semiconductor sector...        │
         │                                     │
         │  ### 5. Market Outlook              │
         │  Tomorrow, the market...            │
         │                                     │
         │  ### 6. Risk Warning                │
         │  - Watch for...                     │
         └─────────────────────────────────────┘
```

### Stage Details

#### Stage 1: Get Market Overview

```
     get_market_overview()
              │
     ┌────────┼────────┬────────────┬─────────────┐
     │        │        │            │             │
     ▼        ▼        ▼            ▼             ▼
┌─────────┐┌─────────┐┌──────────┐┌───────────┐┌──────────┐
│ Get     ││ Get     ││ Get      ││ Get       ││ Get      │
│ Indices ││ Up/Down ││ Limit    ││ Sectors   ││ North    │
│ Data    ││ Counts  ││ Up/Down  ││ Rankings  ││ Flow     │
└────┬────┘└────┬────┘└────┬─────┘└─────┬─────┘└────┬─────┘
     │         │          │            │           │
     │         │          │            │           │
     └─────────┴──────────┴────────────┴───────────┘
                          │
                          ▼
                  MarketOverview
```

#### Data Sources

| Data | Akshare Function | Output |
|------|------------------|--------|
| Index Quotes | `stock_zh_index_spot_em()` | Current price, change, volume |
| Market Stats | `stock_zh_a_spot_em()` | All A-share real-time quotes |
| Sector Rankings | `stock_board_industry_name_em()` | Industry sector performance |
| North-bound Flow | `stock_hsgt_north_net_flow_in_em()` | Daily capital flow |

### Prompt vs Output Format

| Aspect | Stock Analysis | Market Review |
|--------|---------------|---------------|
| **System Prompt** | Constant (~2000 tokens) | None (embedded in user prompt) |
| **User Prompt** | Dynamic data tables | Data + format template |
| **Output Format** | JSON (Decision Dashboard) | Markdown (6 sections) |
| **Temperature** | 0.7 | 0.7 |
| **Max Tokens** | 8192 | 2048 |

### Fallback Behavior

When AI is unavailable, the system generates a template-based report:

```
┌─────────────────────────────────────┐
│   _generate_template_review()       │
│                                     │
│  Uses MarketOverview data to:       │
│  - Determine market mood            │
│    (strong up/slight up/down/etc)   │
│  - Format index data                │
│  - Format statistics table          │
│  - List top/bottom sectors          │
│  - Add generic risk warning         │
│                                     │
│  Output: Basic markdown report      │
│  (no AI interpretation)             │
└─────────────────────────────────────┘
```

---

## 3. Complete System Pipeline

### Overview

The complete system pipeline orchestrates both individual stock analysis and market review, with concurrent processing for efficiency. This is the main entry point when running the application.

### Full Pipeline Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMPLETE SYSTEM PIPELINE                             │
│                            (main.py: main())                                 │
└─────────────────────────────────────────────────────────────────────────────┘

                              [Start]
                                 │
                                 ▼
                    ┌────────────────────────┐
                    │   Parse Arguments      │
                    │   Load Configuration   │
                    │   Setup Logging        │
                    └───────────┬────────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │   Validate Config      │
                    │   Check API Keys       │
                    └───────────┬────────────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
                    ▼                       ▼
          ┌──────────────────┐    ┌──────────────────┐
          │  --market-review │    │  Normal Mode     │
          │  flag set?       │    │  or Schedule     │
          └────────┬─────────┘    └────────┬─────────┘
                   │                       │
                Yes│                       │
                   │                       ▼
                   │            ┌────────────────────────┐
                   │            │   Initialize Pipeline  │
                   │            │   StockAnalysisPipeline│
                   │            └───────────┬────────────┘
                   │                        │
                   │                        ▼
                   │            ┌────────────────────────┐
                   │            │   Load Stock List      │
                   │            │   from Config          │
                   │            └───────────┬────────────┘
                   │                        │
                   │                        ▼
                   │            ┌────────────────────────────────────────┐
                   │            │         ThreadPoolExecutor             │
                   │            │         (max_workers=3)                │
                   │            │                                        │
                   │            │   ┌──────────────────────────────┐     │
                   │            │   │  For each stock in list:     │     │
                   │            │   │                              │     │
                   │            │   │  process_single_stock()      │     │
                   │            │   │  ├─ fetch_and_save_data()    │     │
                   │            │   │  └─ analyze_stock()          │     │
                   │            │   │     ├─ Get realtime quote    │     │
                   │            │   │     ├─ Get chip data         │     │
                   │            │   │     ├─ Run trend analyzer    │     │
                   │            │   │     ├─ Search news intel     │     │
                   │            │   │     ├─ Build context         │     │
                   │            │   │     └─ AI analysis           │     │
                   │            │   └──────────────────────────────┘     │
                   │            │                                        │
                   │            │   Running concurrently:                │
                   │            │   [Stock 1] [Stock 2] [Stock 3] ...   │
                   │            │                                        │
                   │            └───────────────┬────────────────────────┘
                   │                            │
                   │                            ▼
                   │            ┌────────────────────────┐
                   │            │   Collect Results      │
                   │            │   List[AnalysisResult] │
                   │            └───────────┬────────────┘
                   │                        │
                   │                        ▼
                   │            ┌────────────────────────┐
                   │            │   Send Notifications   │
                   │            │   (if enabled)         │
                   │            │                        │
                   │            │   generate_dashboard_  │
                   │            │   report()             │
                   │            │                        │
                   │            │   send() to all        │
                   │            │   channels             │
                   │            └───────────┬────────────┘
                   │                        │
                   │                        ▼
                   │            ┌────────────────────────┐
                   │            │   Market Review        │
                   │            │   Enabled?             │
                   │            └───────────┬────────────┘
                   │                        │
                   │           ┌────────────┴────────────┐
                   │           │                         │
                   │          Yes                       No
                   │           │                         │
                   ▼           ▼                         │
          ┌──────────────────────────┐                   │
          │   run_market_review()    │                   │
          │                          │                   │
          │   1. Get market overview │                   │
          │   2. Search market news  │                   │
          │   3. Build prompt        │                   │
          │   4. Generate AI report  │                   │
          │   5. Send notification   │                   │
          └────────────┬─────────────┘                   │
                       │                                 │
                       └─────────────┬───────────────────┘
                                     │
                                     ▼
                          ┌────────────────────┐
                          │   Output Summary   │
                          │   Log Statistics   │
                          └────────────────────┘
                                     │
                                     ▼
                                  [End]
```

### Execution Modes

The system supports three execution modes:

```
                         ┌─────────────────┐
                         │  Command Line   │
                         │  Arguments      │
                         └────────┬────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
              ▼                   ▼                   ▼
    ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
    │ --market-review  │ │ --schedule       │ │ (default)        │
    │                  │ │                  │ │                  │
    │ Only run market  │ │ Run daily at    │ │ Single run:      │
    │ review pipeline  │ │ scheduled time   │ │ stocks + market  │
    │ Skip stock       │ │ (default 18:00) │ │ review           │
    │ analysis         │ │                  │ │                  │
    └──────────────────┘ └──────────────────┘ └──────────────────┘
```

### Concurrency Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CONCURRENT PROCESSING                                │
└─────────────────────────────────────────────────────────────────────────────┘

Stock List: [600519, 000001, 300750, 002594, 600036]
                    │
                    ▼
         ┌─────────────────────────┐
         │    ThreadPoolExecutor   │
         │    max_workers = 3      │
         └─────────────────────────┘
                    │
      ┌─────────────┼─────────────┐
      │             │             │
      ▼             ▼             ▼
 ┌─────────┐  ┌─────────┐  ┌─────────┐
 │ Worker1 │  │ Worker2 │  │ Worker3 │
 │ 600519  │  │ 000001  │  │ 300750  │  ← Running
 └────┬────┘  └────┬────┘  └────┬────┘
      │           │            │
      ▼           │            │
 Complete         │            │
      │           ▼            │
      │       Complete         │
      │           │            ▼
      │           │        Complete
      │           │            │
      ▼           ▼            ▼
 ┌─────────┐  ┌─────────┐  ┌─────────┐
 │ Worker1 │  │ Worker2 │  │         │
 │ 002594  │  │ 600036  │  │ (idle)  │  ← Next batch
 └─────────┘  └─────────┘  └─────────┘

Why max_workers=3?
- Avoid triggering API rate limits
- Prevent IP blocking from data sources
- Balance speed vs stability
```

### Notification Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         NOTIFICATION FLOW                                    │
└─────────────────────────────────────────────────────────────────────────────┘

        List[AnalysisResult]
                │
                ▼
    ┌───────────────────────────┐
    │ generate_dashboard_report │
    │                           │
    │ Creates detailed report   │
    │ with all analysis data    │
    └─────────────┬─────────────┘
                  │
                  ├──────────────────────────────────┐
                  │                                  │
                  ▼                                  ▼
    ┌───────────────────────────┐    ┌───────────────────────────┐
    │ save_report_to_file()     │    │ generate_wechat_dashboard │
    │                           │    │                           │
    │ ./reports/YYYY-MM-DD.md   │    │ Condensed version for     │
    │                           │    │ push notifications        │
    └───────────────────────────┘    └─────────────┬─────────────┘
                                                   │
                                                   ▼
                                     ┌───────────────────────────┐
                                     │  NotificationService.     │
                                     │  send()                   │
                                     └─────────────┬─────────────┘
                                                   │
           ┌───────────────────┬───────────────────┼───────────────────┬───────────────────┐
           │                   │                   │                   │                   │
           ▼                   ▼                   ▼                   ▼                   ▼
    ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
    │   WeChat    │     │   Feishu    │     │  Telegram   │     │   Email     │     │  Custom     │
    │   Work      │     │   (Lark)    │     │   Bot       │     │   SMTP      │     │  Webhook    │
    │             │     │             │     │             │     │             │     │             │
    │  Webhook    │     │  Webhook    │     │  Bot API    │     │  sendmail   │     │  POST JSON  │
    └─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘

All configured channels receive notifications simultaneously.
Failures in one channel don't affect others.
```

---

## 4. Data Flow Summary

### Complete Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMPLETE DATA FLOW                                   │
└─────────────────────────────────────────────────────────────────────────────┘

    EXTERNAL DATA SOURCES                    INTERNAL PROCESSING
    ═══════════════════                      ═══════════════════

    ┌─────────────┐
    │   Akshare   │──────┐
    │  (Primary)  │      │
    └─────────────┘      │
                         │     ┌───────────────────┐
    ┌─────────────┐      ├────▶│  DataFetcher      │
    │   Tushare   │──────┤     │  Manager          │
    │  (Backup)   │      │     └─────────┬─────────┘
    └─────────────┘      │               │
                         │               ▼
    ┌─────────────┐      │     ┌───────────────────┐
    │  Akshare    │──────┼────▶│  SQLite Database  │
    │  Realtime   │      │     │  (storage.py)     │
    └─────────────┘      │     └─────────┬─────────┘
                         │               │
    ┌─────────────┐      │               │
    │  Akshare    │──────┘               │
    │  Chips      │                      │
    └─────────────┘                      │
                                         │
    ┌─────────────┐                      │
    │   Tavily    │──────┐               │
    │  (Primary)  │      │               │
    └─────────────┘      │               │
                         │               │
    ┌─────────────┐      │     ┌─────────▼─────────┐
    │  SerpAPI    │──────┴────▶│  Context Builder  │
    │  (Backup)   │            │  (_enhance_       │
    └─────────────┘            │   context)        │
                               └─────────┬─────────┘
                                         │
                                         │
                               ┌─────────▼─────────┐
                               │  StockTrend       │
                               │  Analyzer         │
                               │  (Rule-based)     │
                               └─────────┬─────────┘
                                         │
                                         │
                               ┌─────────▼─────────┐
                               │  Prompt Builder   │
                               │  (_format_prompt) │
                               └─────────┬─────────┘
                                         │
                                         │
    AI SERVICES                          │
    ═══════════                          │
                                         │
    ┌─────────────┐            ┌─────────▼─────────┐
    │  Gemini     │◀───────────│  GeminiAnalyzer   │
    │  (Primary)  │            │                   │
    └─────────────┘            └─────────┬─────────┘
                                         │
    ┌─────────────┐                      │
    │  OpenAI     │◀── (fallback) ───────┤
    │ Compatible  │                      │
    └─────────────┘                      │
                                         │
                               ┌─────────▼─────────┐
                               │  Response Parser  │
                               │  (_parse_response)│
                               └─────────┬─────────┘
                                         │
                                         │
    OUTPUTS                              │
    ═══════                              │
                                         │
                               ┌─────────▼─────────┐
                               │ AnalysisResult    │
                               │ (Structured Data) │
                               └─────────┬─────────┘
                                         │
              ┌──────────────────────────┼──────────────────────────┐
              │                          │                          │
              ▼                          ▼                          ▼
    ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
    │  Local Report   │        │  Push Notifs    │        │  Console Log    │
    │  (Markdown)     │        │  (Multi-channel)│        │  (Summary)      │
    └─────────────────┘        └─────────────────┘        └─────────────────┘
```

### Data Transformation Summary

| Stage | Input | Transformation | Output |
|-------|-------|----------------|--------|
| **Data Fetch** | Stock code | API calls | OHLCV DataFrame |
| **Storage** | DataFrame | SQLite save + MA calculation | Analysis context dict |
| **Realtime** | Stock code | Akshare API | RealtimeQuote object |
| **Chips** | Stock code | Akshare API | ChipDistribution object |
| **Trend Analysis** | OHLCV DataFrame | Rule-based scoring | TrendAnalysisResult |
| **News Search** | Stock name + keywords | Search API calls | SearchResponse list |
| **Context Build** | All above data | Dict merging | Enhanced context dict |
| **Prompt Build** | Context dict | Markdown formatting | User prompt string |
| **AI Analysis** | System + User prompt | LLM inference | JSON response |
| **Parse Response** | JSON string | Parse + validate | AnalysisResult object |
| **Notification** | AnalysisResult list | Report generation | Markdown messages |

---

## Appendix: Key Method Reference

### main.py
| Method | Purpose |
|--------|---------|
| `main()` | Entry point, arg parsing, mode selection |
| `run_full_analysis()` | Orchestrates stocks + market review |
| `run_market_review()` | Standalone market review execution |
| `StockAnalysisPipeline.run()` | Main stock analysis loop |
| `StockAnalysisPipeline.process_single_stock()` | Single stock processing |
| `StockAnalysisPipeline.analyze_stock()` | Enhanced analysis with all data |
| `StockAnalysisPipeline._enhance_context()` | Merge all data sources |

### analyzer.py
| Method | Purpose |
|--------|---------|
| `GeminiAnalyzer.analyze()` | Main AI analysis entry |
| `GeminiAnalyzer._format_prompt()` | Build user prompt from context |
| `GeminiAnalyzer._call_api_with_retry()` | API call with retry/fallback |
| `GeminiAnalyzer._parse_response()` | Parse JSON from AI response |

### market_analyzer.py
| Method | Purpose |
|--------|---------|
| `MarketAnalyzer.run_daily_review()` | Main market review entry |
| `MarketAnalyzer.get_market_overview()` | Fetch all market data |
| `MarketAnalyzer.search_market_news()` | Search market-related news |
| `MarketAnalyzer.generate_market_review()` | AI report generation |
| `MarketAnalyzer._build_review_prompt()` | Build market review prompt |

### search_service.py
| Method | Purpose |
|--------|---------|
| `SearchService.search_stock_news()` | Single query stock news search |
| `SearchService.search_comprehensive_intel()` | Multi-dimensional search |
| `SearchService.format_intel_report()` | Format results for AI |

---

*Document generated: 2026-01-12*
*Related document: PROMPTS_DOCUMENTATION.md*
