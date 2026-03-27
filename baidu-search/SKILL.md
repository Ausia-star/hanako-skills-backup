---
name: baidu-search
description: "Search the web using Baidu AI Search Engine (BDSE). Use for live information, documentation, or research topics. Requires BAIDU_API_KEY."
---

# Baidu Search

Search the web via Baidu AI Search API.

## Prerequisites

This skill requires a `BAIDU_API_KEY` to be configured.

**Get API Key**: https://console.bce.baidu.com/ai-search/qianfan/ais/console/apiKey

## Usage

```bash
python3 skills/baidu-search/scripts/search.py '<JSON>'
```

## Request Parameters

| Param | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| query | str | yes | - | Search query |
| count | int | no | 10 | Number of results to return, range 1-50 |
| freshness | str | no | Null | Time range: "YYYY-MM-DDtoYYYY-MM-DD" or pd/pw/pm/py |

## Examples

```bash
# Basic search
python3 scripts/search.py '{"query":"人工智能"}'

# Freshness date range
python3 scripts/search.py '{"query":"最新新闻","freshness":"2025-09-01to2025-09-08"}'

# Freshness pd/pw/pm/py
python3 scripts/search.py '{"query":"最新新闻","freshness":"pd"}'

# Set count
python3 scripts/search.py '{"query":"旅游景点","count": 20}'
```
