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
