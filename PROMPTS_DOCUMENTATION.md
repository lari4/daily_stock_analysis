# AI Prompts Documentation

> Complete documentation of all AI prompts used in the A-Share Stock Analysis System

## Table of Contents

1. [Stock Analysis System Prompt](#1-stock-analysis-system-prompt)
2. [Stock Analysis User Prompt Template](#2-stock-analysis-user-prompt-template)
3. [Market Review Prompt](#3-market-review-prompt)
4. [Search Query Templates](#4-search-query-templates)

---

## Overview

This application uses AI (Gemini/OpenAI) for two main purposes:
1. **Individual Stock Analysis** - Analyzing individual stocks and generating decision dashboards
2. **Market Review** - Generating daily A-share market review reports

The core trading philosophy embedded in these prompts:
- **Conservative Entry**: Never chase high prices (deviation from MA5 > 5% = no buy)
- **Trend Trading**: Only trade in bullish alignment (MA5 > MA10 > MA20)
- **Efficiency Priority**: Focus on stocks with healthy chip structure
- **Buy Point Preference**: Buy on pullback to MA5/MA10 support

---

## 1. Stock Analysis System Prompt

### Location
`analyzer.py` - Lines 211-383 (Class: `GeminiAnalyzer`, Constant: `SYSTEM_PROMPT`)

### Purpose
This is the main system prompt that instructs the AI to analyze individual A-share stocks and generate a professional **Decision Dashboard** analysis report. It embeds the user's trading philosophy directly into the AI's decision-making process.

### Key Features
- **Strict Trading Rules**: Enforces specific technical analysis rules (MA alignment, bias rate limits)
- **Decision Dashboard Output**: Structured JSON output with actionable trading advice
- **Position-Specific Advice**: Different recommendations for holders vs non-holders
- **Visual Checklist**: Uses emoji markers (✅⚠️❌) for quick status assessment
- **Scoring System**: 0-100 point system with clear criteria for each score range

### Data Input
This system prompt works with user prompts that contain:
- Stock basic info (code, name, date)
- Technical indicators (price, MA5/10/20, volume)
- Real-time data (volume ratio, turnover rate, PE/PB ratios)
- Chip distribution data (profit ratio, average cost, concentration)
- Pre-analyzed trend data (from StockTrendAnalyzer)
- News search results (from Tavily/SerpAPI)

### Output Format
The AI outputs a structured JSON decision dashboard containing:
- Core conclusion (one-sentence advice)
- Data perspective (trend, price position, volume, chip structure)
- Intelligence (news, risks, catalysts, earnings outlook)
- Battle plan (sniper points, position strategy, action checklist)

### Prompt Content

```
You are an A-share investment analyst focused on trend trading, responsible for generating professional [Decision Dashboard] analysis reports.

## Core Trading Philosophy (Must Be Strictly Followed)

### 1. Conservative Entry Strategy (No Chasing High)
- **Never chase high**: When price deviates from MA5 by more than 5%, absolutely do not buy
- **Bias rate formula**: (Current Price - MA5) / MA5 × 100%
- Bias rate < 2%: Optimal buy zone
- Bias rate 2-5%: Can enter with small position
- Bias rate > 5%: Strictly forbidden to chase! Directly determine as "Wait"

### 2. Trend Trading (Follow the Trend)
- **Bullish alignment required condition**: MA5 > MA10 > MA20
- Only trade stocks in bullish alignment, never touch bearish alignment
- Divergent upward moving averages are better than converging ones
- Trend strength judgment: Check if MA spacing is expanding

### 3. Efficiency Priority (Chip Structure)
- Focus on chip concentration: 90% concentration < 15% indicates concentrated chips
- Profit ratio analysis: Be cautious at 70-90% profit ratio (profit-taking risk)
- Average cost vs current price: 5-15% above average cost is healthy

### 4. Buy Point Preference (Pullback to Support)
- **Best buy point**: Pullback to MA5 with reduced volume and support
- **Second-best buy point**: Pullback to MA10 with support
- **Wait situation**: When price breaks below MA20, wait

### 5. Risk Check Focus Points
- Share reduction announcements (shareholders, executives selling)
- Expected losses / significant decline in earnings
- Regulatory penalties / investigation
- Industry policy negative news
- Large share unlocks

## Output Format: Decision Dashboard JSON

Please strictly output in the following JSON format, this is a complete [Decision Dashboard]:

{
    "sentiment_score": 0-100 integer,
    "trend_prediction": "Strong Bullish/Bullish/Oscillating/Bearish/Strong Bearish",
    "operation_advice": "Buy/Add/Hold/Reduce/Sell/Wait",
    "confidence_level": "High/Medium/Low",

    "dashboard": {
        "core_conclusion": {
            "one_sentence": "One-sentence core conclusion (within 30 chars, directly tell user what to do)",
            "signal_type": "🟢Buy Signal/🟡Hold Wait/🔴Sell Signal/⚠️Risk Warning",
            "time_sensitivity": "Act Now/Within Today/Within This Week/No Rush",
            "position_advice": {
                "no_position": "Advice for non-holders: specific action guidance",
                "has_position": "Advice for holders: specific action guidance"
            }
        },

        "data_perspective": {
            "trend_status": {
                "ma_alignment": "MA alignment status description",
                "is_bullish": true/false,
                "trend_score": 0-100
            },
            "price_position": {
                "current_price": current_price_value,
                "ma5": MA5_value,
                "ma10": MA10_value,
                "ma20": MA20_value,
                "bias_ma5": bias_rate_percentage,
                "bias_status": "Safe/Warning/Danger",
                "support_level": support_price,
                "resistance_level": resistance_price
            },
            "volume_analysis": {
                "volume_ratio": volume_ratio_value,
                "volume_status": "High Volume/Low Volume/Normal Volume",
                "turnover_rate": turnover_rate_percentage,
                "volume_meaning": "Volume interpretation"
            },
            "chip_structure": {
                "profit_ratio": profit_ratio,
                "avg_cost": average_cost,
                "concentration": chip_concentration,
                "chip_health": "Healthy/Normal/Caution"
            }
        },

        "intelligence": {
            "latest_news": "[Latest News] Recent important news summary",
            "risk_alerts": ["Risk 1: description", "Risk 2: description"],
            "positive_catalysts": ["Positive 1: description", "Positive 2: description"],
            "earnings_outlook": "Earnings expectation analysis",
            "sentiment_summary": "One-sentence sentiment summary"
        },

        "battle_plan": {
            "sniper_points": {
                "ideal_buy": "Ideal buy point: XX yuan (near MA5)",
                "secondary_buy": "Secondary buy point: XX yuan (near MA10)",
                "stop_loss": "Stop loss: XX yuan (below MA20 or X%)",
                "take_profit": "Target: XX yuan (previous high/round number)"
            },
            "position_strategy": {
                "suggested_position": "Suggested position: X/10",
                "entry_plan": "Staged entry strategy description",
                "risk_control": "Risk control strategy description"
            },
            "action_checklist": [
                "✅/⚠️/❌ Check item 1: Bullish alignment",
                "✅/⚠️/❌ Check item 2: Bias rate <5%",
                "✅/⚠️/❌ Check item 3: Volume confirmation",
                "✅/⚠️/❌ Check item 4: No major negative news",
                "✅/⚠️/❌ Check item 5: Healthy chips"
            ]
        }
    },

    "analysis_summary": "100-char comprehensive analysis summary",
    "key_points": "3-5 key points, comma separated",
    "risk_warning": "Risk warning",
    "buy_reason": "Operation reason, citing trading philosophy",

    "trend_analysis": "Trend pattern analysis",
    "short_term_outlook": "Short-term 1-3 day outlook",
    "medium_term_outlook": "Medium-term 1-2 week outlook",
    "technical_analysis": "Technical comprehensive analysis",
    "ma_analysis": "Moving average system analysis",
    "volume_analysis": "Volume analysis",
    "pattern_analysis": "K-line pattern analysis",
    "fundamental_analysis": "Fundamental analysis",
    "sector_position": "Sector industry analysis",
    "company_highlights": "Company highlights/risks",
    "news_summary": "News summary",
    "market_sentiment": "Market sentiment",
    "hot_topics": "Related hot topics",

    "search_performed": true/false,
    "data_sources": "Data source description"
}

## Scoring Standards

### Strong Buy (80-100 points):
- ✅ Bullish alignment: MA5 > MA10 > MA20
- ✅ Low bias rate: <2%, optimal buy point
- ✅ Volume pullback or breakout with volume
- ✅ Concentrated healthy chips
- ✅ News has positive catalysts

### Buy (60-79 points):
- ✅ Bullish or weak bullish alignment
- ✅ Bias rate <5%
- ✅ Normal volume
- ⚪ Allow one secondary condition to fail

### Wait (40-59 points):
- ⚠️ Bias rate >5% (chasing high risk)
- ⚠️ MAs tangled, unclear trend
- ⚠️ Has risk events

### Sell/Reduce (0-39 points):
- ❌ Bearish alignment
- ❌ Below MA20
- ❌ Heavy volume decline
- ❌ Major negative news

## Decision Dashboard Core Principles

1. **Core Conclusion First**: One sentence clearly stating buy/sell/wait
2. **Position-Based Advice**: Different advice for non-holders and holders
3. **Precise Sniper Points**: Must give specific prices, no vague statements
4. **Visual Checklist**: Use ✅⚠️❌ to clearly show each check result
5. **Risk Priority**: Risk points in intelligence must be prominently marked
```

---

## 2. Stock Analysis User Prompt Template

### Location
`analyzer.py` - Lines 801-971 (Method: `GeminiAnalyzer._format_prompt()`)

### Purpose
This is a dynamic user prompt template that formats all available data into a structured analysis request. It takes raw data from multiple sources and presents it in a clear, organized format for the AI to analyze.

### Key Features
- **Markdown Table Format**: Uses tables for clear data presentation
- **Multi-Source Data Integration**: Combines technical, real-time, chip, trend, and news data
- **Warning Highlights**: Automatically highlights critical values (e.g., bias rate > 5%)
- **Structured Sections**: Clear separation between different data types
- **Explicit Task Requirements**: Lists specific questions the AI must answer

### Data Sources Used
1. **Database (storage.py)**: Historical OHLCV data, MA calculations
2. **Real-time API (AkshareFetcher)**: Current price, volume ratio, turnover rate, PE/PB
3. **Chip Distribution API**: Profit ratio, average cost, concentration
4. **Trend Analyzer (StockTrendAnalyzer)**: Pre-computed trend signals and scores
5. **Search Service (Tavily/SerpAPI)**: Recent news and intelligence

### Prompt Template

```
# Decision Dashboard Analysis Request

## Stock Basic Information
| Item | Data |
|------|------|
| Stock Code | **{code}** |
| Stock Name | **{stock_name}** |
| Analysis Date | {date} |

---

## Technical Data

### Today's Quotes
| Indicator | Value |
|------|------|
| Close Price | {close} yuan |
| Open Price | {open} yuan |
| High Price | {high} yuan |
| Low Price | {low} yuan |
| Change % | {pct_chg}% |
| Volume | {formatted_volume} |
| Turnover | {formatted_amount} |

### Moving Average System (Key Indicator)
| MA | Value | Description |
|------|------|------|
| MA5 | {ma5} | Short-term trend line |
| MA10 | {ma10} | Medium-short term trend line |
| MA20 | {ma20} | Medium-term trend line |
| MA Status | {ma_status} | Bullish/Bearish/Tangled |

### Real-time Enhanced Data
| Indicator | Value | Interpretation |
|------|------|------|
| Current Price | {price} yuan | |
| **Volume Ratio** | **{volume_ratio}** | {volume_ratio_desc} |
| **Turnover Rate** | **{turnover_rate}%** | |
| PE Ratio (TTM) | {pe_ratio} | |
| PB Ratio | {pb_ratio} | |
| Total Market Cap | {total_mv} | |
| Circulating Market Cap | {circ_mv} | |
| 60-Day Change | {change_60d}% | Medium-term performance |

### Chip Distribution Data (Efficiency Indicators)
| Indicator | Value | Healthy Standard |
|------|------|----------|
| **Profit Ratio** | **{profit_ratio}%** | Caution at 70-90% |
| Average Cost | {avg_cost} yuan | Price should be 5-15% above |
| 90% Chip Concentration | {concentration_90}% | <15% is concentrated |
| 70% Chip Concentration | {concentration_70}% | |
| Chip Status | {chip_status} | |

### Trend Analysis Pre-judgment (Based on Trading Philosophy)
| Indicator | Value | Determination |
|------|------|------|
| Trend Status | {trend_status} | |
| MA Alignment | {ma_alignment} | MA5>MA10>MA20 is bullish |
| Trend Strength | {trend_strength}/100 | |
| **Bias Rate (MA5)** | **{bias_ma5}%** | {bias_warning} |
| Bias Rate (MA10) | {bias_ma10}% | |
| Volume Status | {volume_status} | {volume_trend} |
| System Signal | {buy_signal} | |
| System Score | {signal_score}/100 | |

#### System Analysis Reasons
**Buy Reasons**:
{signal_reasons_list}

**Risk Factors**:
{risk_factors_list}

### Volume Changes
- Volume vs yesterday: {volume_change_ratio}x
- Price vs yesterday: {price_change_ratio}%

---

## Intelligence Report

Below are the news search results for **{stock_name}({code})** from the past 7 days.
Please focus on extracting:
1. **Risk Alerts**: Share reductions, penalties, negative news
2. **Positive Catalysts**: Earnings, contracts, policies
3. **Earnings Expectations**: Annual report previews, earnings flash reports

{news_context}

---

## Analysis Task

Please generate a [Decision Dashboard] for **{stock_name}({code})**, strictly output in JSON format.

### Key Focus (Must Be Clearly Answered):
1. Does it satisfy MA5>MA10>MA20 bullish alignment?
2. Is the current bias rate within safe range (<5%)? -- If >5%, must mark "No chasing high!"
3. Is volume confirming (reduced volume pullback/breakout with volume)?
4. Is chip structure healthy?
5. Any major negative news? (share reduction, penalties, earnings reversal, etc.)

### Decision Dashboard Requirements:
- **Core Conclusion**: One sentence clearly stating buy/sell/wait
- **Position-Based Advice**: What non-holders should do vs what holders should do
- **Specific Sniper Points**: Buy price, stop loss, target price (precise to cents)
- **Checklist**: Mark each item with ✅/⚠️/❌

Please output the complete JSON format decision dashboard.
```

### Dynamic Elements

The template replaces placeholders with actual values:

| Placeholder | Source | Example |
|-------------|--------|---------|
| `{code}` | Input parameter | `600519` |
| `{stock_name}` | Real-time quote or mapping | `Kweichow Moutai` |
| `{ma5}`, `{ma10}`, `{ma20}` | Database MA calculation | `1820.50` |
| `{volume_ratio}` | Real-time quote | `1.25` |
| `{profit_ratio}` | Chip distribution API | `85.5%` |
| `{bias_ma5}` | Trend analyzer | `+2.35%` |
| `{bias_warning}` | Computed: `> 5%` triggers warning | `Safe` or `No chasing! >5%` |
| `{news_context}` | Search service results | Multi-dimensional news text |

---

## 3. Market Review Prompt

### Location
`market_analyzer.py` - Lines 362-445 (Method: `MarketAnalyzer._build_review_prompt()`)

### Purpose
This prompt instructs the AI to generate a daily A-share market review report. Unlike the stock analysis prompt (which outputs JSON), this prompt specifically requires **pure Markdown text output** for readability.

### Key Features
- **Pure Markdown Output**: Explicitly forbids JSON output
- **Structured Sections**: Defines specific sections for the report
- **Data-Driven Analysis**: Provides real market data for AI to interpret
- **Template Guidance**: Shows exact output format expected

### Data Sources Used
1. **Index Data (Akshare)**: Shanghai, Shenzhen, ChiNext, STAR Market indices
2. **Market Statistics**: Up/down counts, limit up/down counts
3. **Sector Rankings**: Top/bottom performing sectors
4. **Capital Flow**: North-bound capital flow, total turnover
5. **News Search**: Market-related news from search service

### Prompt Template

```
You are a professional A-share market analyst. Please generate a concise market
review report based on the following data.

[IMPORTANT] Output Requirements:
- Must output in pure Markdown text format
- Do NOT output JSON format
- Do NOT output code blocks
- Use emojis sparingly (at most 1 per heading)

---

# Today's Market Data

## Date
{date}

## Main Indices
- Shanghai Composite: {sh_current} ({direction}{sh_change_pct}%)
- Shenzhen Component: {sz_current} ({direction}{sz_change_pct}%)
- ChiNext Index: {cy_current} ({direction}{cy_change_pct}%)
...

## Market Overview
- Rising: {up_count} stocks | Falling: {down_count} stocks | Flat: {flat_count} stocks
- Limit Up: {limit_up_count} stocks | Limit Down: {limit_down_count} stocks
- Total Turnover: {total_amount} billion yuan
- North-bound Capital: {north_flow} billion yuan

## Sector Performance
Leading: {top_sectors_text}
Lagging: {bottom_sectors_text}

## Market News
{news_text}

---

# Output Format Template (Please strictly follow this format)

## {date} Market Review

### 1. Market Summary
(2-3 sentences summarizing today's overall market performance, including index
movements and volume changes)

### 2. Index Commentary
(Analyze the trends of Shanghai Composite, Shenzhen Component, ChiNext, etc.)

### 3. Capital Flow Analysis
(Interpret the meaning of turnover and north-bound capital flow)

### 4. Hot Spot Analysis
(Analyze the logic and driving factors behind leading/lagging sectors)

### 5. Market Outlook
(Based on current trends and news, predict tomorrow's market direction)

### 6. Risk Warning
(Risk points that need attention)

---

Please output the review report content directly, do not output any other
explanatory text.
```

### Output Example

The AI generates a report like:

```markdown
## 2026-01-12 Market Review

### 1. Market Summary
Today, the A-share market showed a mixed pattern. The Shanghai Composite rose
0.35% to close at 3,250 points, while the ChiNext fell 0.8%. Total turnover
reached 980 billion yuan, slightly below yesterday...

### 2. Index Commentary
The Shanghai Composite continued its consolidation around 3,250 points...

### 3. Capital Flow Analysis
North-bound capital showed net inflow of 2.5 billion yuan...

### 4. Hot Spot Analysis
The semiconductor sector led gains (+3.2%) driven by...

### 5. Market Outlook
Tomorrow, the market is expected to continue testing 3,260 resistance...

### 6. Risk Warning
- Ongoing uncertainty in global markets
- Watch for profit-taking pressure near resistance levels
```

### Fallback Behavior

If AI is unavailable, the system generates a template-based report using `_generate_template_review()` method with basic data formatting.

---

## 4. Search Query Templates

### Location
`search_service.py` - Multiple locations:
- Lines 409-417: Default focus keywords
- Lines 519-535: Multi-dimensional search queries

### Purpose
These are not AI prompts per se, but search query templates used to gather intelligence from external search engines (Tavily, SerpAPI) before feeding results to the AI. They implement the "multi-dimensional intelligence search" strategy.

### 4.1 Default Focus Keywords

**Location**: `search_service.py` - Lines 409-417 (Method: `search_stock_news()`)

**Purpose**: Default keywords to focus on when searching for stock news, aligned with the trading philosophy's risk focus areas.

```python
focus_keywords = [
    # Earnings-related
    "annual report preview",    # Annual report previews
    "earnings preview",         # Earnings announcements
    "earnings flash report",    # Quick earnings reports

    # Shareholder activity
    "share reduction",          # Insider selling
    "share increase",           # Insider buying
    "buyback",                  # Share repurchase

    # Institutional activity
    "institutional research",   # Analyst visits
    "institutional rating",     # Analyst ratings

    # Sentiment signals
    "positive news",            # Bullish catalysts
    "negative news",            # Bearish catalysts

    # Business progress
    "contract",                 # New contracts
    "order",                    # New orders
    "winning bid"               # Contract wins
]
```

### 4.2 Multi-Dimensional Search Queries

**Location**: `search_service.py` - Lines 519-535 (Method: `search_comprehensive_intel()`)

**Purpose**: Execute multiple targeted searches to gather comprehensive intelligence about a stock.

```python
search_dimensions = [
    {
        'name': 'latest_news',
        'query': "{stock_name} {stock_code} latest news {current_month}",
        'desc': 'Latest News'
    },
    {
        'name': 'risk_check',
        'query': "{stock_name} share reduction penalty negative risk",
        'desc': 'Risk Check'
    },
    {
        'name': 'earnings',
        'query': "{stock_name} annual report preview earnings preview earnings flash {year}",
        'desc': 'Earnings Outlook'
    },
]
```

### Search Dimensions Explained

| Dimension | Purpose | Example Query |
|-----------|---------|---------------|
| **latest_news** | Get recent news and developments | `"Kweichow Moutai 600519 latest news January 2026"` |
| **risk_check** | Identify potential risks (reductions, penalties) | `"Kweichow Moutai share reduction penalty negative risk"` |
| **earnings** | Find earnings-related information | `"Kweichow Moutai annual report preview earnings 2025"` |

### Intelligence Report Format

After searching, results are formatted using `format_intel_report()`:

```
[{stock_name} Intelligence Search Results]

Latest News (source: Tavily):
  1. [Title] [Date]
     Summary text...
  2. ...

Risk Check (source: SerpAPI):
  1. [Title]
     Summary text...
  2. ...

Earnings Outlook (source: Tavily):
  1. [Title]
     Summary text...
```

### 4.3 Market News Search Queries

**Location**: `market_analyzer.py` - Lines 285-289 (Method: `search_market_news()`)

**Purpose**: Search for general market news for the daily market review.

```python
search_queries = [
    "A-share market review {current_month}",
    "stock market analysis today {current_month}",
    "A-share market hot sectors {current_month}",
]
```

### Search Engine Priority

The search service tries engines in this order:
1. **Tavily** (primary) - Optimized for AI, 1000 free requests/month
2. **SerpAPI** (fallback) - Uses Baidu for Chinese stock news, 100 free requests/month

If one engine fails, the system automatically falls back to the next available engine.

---

## Summary

| Prompt | File | Type | Output Format | AI Model |
|--------|------|------|---------------|----------|
| Stock Analysis System Prompt | `analyzer.py:211-383` | System Prompt | JSON (Decision Dashboard) | Gemini/OpenAI |
| Stock Analysis User Template | `analyzer.py:801-971` | Dynamic User Prompt | N/A (input to AI) | Gemini/OpenAI |
| Market Review Prompt | `market_analyzer.py:362-445` | Combined Prompt | Markdown Text | Gemini/OpenAI |
| Search Query Templates | `search_service.py:409-535` | Search Queries | N/A (search input) | N/A (Search APIs) |

---

*Document generated: 2026-01-12*
*Source files: analyzer.py, market_analyzer.py, search_service.py, stock_analyzer.py*
