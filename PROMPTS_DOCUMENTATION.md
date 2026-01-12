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
