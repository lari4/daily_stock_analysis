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
