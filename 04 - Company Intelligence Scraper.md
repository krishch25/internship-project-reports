# Company Intelligence Scraper (App2) — Comprehensive Project Report

**Project Name:** Company Intelligence Scraper v2  
**Developer:** Krish Choudhary  
**Organization:** Ernst & Young — AI Incubator Division  
**Date:** April 2026  
**Status:** Active Development (Fully Functional)  
**Source Location:** `/Users/krishchoudhary/GITHUB/SCRAPY/scrapy/app2/`

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Complete Source Structure](#3-complete-source-structure)
4. [Technology Stack](#4-technology-stack)
5. [Three-Phase Pipeline — Deep Dive](#5-three-phase-pipeline)
6. [Scrapy Scraping Engine — 11 Spiders](#6-scrapy-scraping-engine)
7. [API Scrapers (Non-Scrapy)](#7-api-scrapers)
8. [AI Agents — Discovery, Extraction, Health](#8-ai-agents)
9. [Phase 2: Rule-Based Enrichment (Zero Tokens)](#9-phase-2-enrichment)
10. [Phase 3: AI Intelligence (Single Call Optimization)](#10-phase-3-ai-intelligence)
11. [AI Engine — Dual Provider with Fallback](#11-ai-engine)
12. [Three-Layer Deduplication System](#12-deduplication-system)
13. [Real-Time Progress (SSE)](#13-real-time-progress)
14. [Database Schema (Supabase)](#14-database-schema)
15. [Backend API — Complete Reference](#15-backend-api)
16. [Frontend Dashboard (React)](#16-frontend-dashboard)
17. [Anti-Bot & Resilience](#17-anti-bot--resilience)
18. [Configuration Reference](#18-configuration-reference)
19. [Scraped Data Examples](#19-scraped-data)
20. [Effects & Metrics](#20-effects--metrics)
21. [How to Recreate](#21-how-to-recreate)

---

## 1. Executive Summary

This is an enterprise-grade web scraping and intelligence platform. Give it a company name ("Apple", "Adani", "Ernst and Young") and it:
1. **Scrapes 200+ sources** across 11 segments in parallel (news, financial, legal, social, YouTube, Twitter, etc.)
2. **Enriches every item** with sentiment, category, and summary using ZERO AI tokens (rule-based keyword matching)
3. **Generates a unified AI intelligence report** in ONE API call (~2,000 tokens) — covering entities, risk score, anomalies, sentiment trends, executive briefing, and competitors
4. **Stores everything** in Supabase PostgreSQL and exports to CSV/JSON
5. **Streams real-time progress** to a React frontend via Server-Sent Events

The key innovation is the **96% token reduction**: previous approach used ~48,000 tokens across 7 AI calls per company; this system achieves better results with ~2,000 tokens in 1 call.

---

## 2. Problem Statement

### Domain: Corporate Intelligence & Due Diligence

| Problem | Impact | This System's Solution |
|---------|--------|----------------------|
| Manual research covers 5-10 sources | Critical signals missed | **200+ sources automated** across 11 segments |
| 8-12 hours per company | Expensive billable hours | **15-30 minutes** fully automated |
| ~48,000 AI tokens per company (7 calls) | $2-5 per company in API costs | **~2,000 tokens in 1 call (96% reduction)** |
| Duplicate content across sources | Polluted analysis | **3-layer SHA-256 deduplication** |
| No real-time progress feedback | Users wait blindly | **SSE live progress streaming** |
| Sources change/break frequently | Stale data, failures | **SourceHealthAgent** auto-disables dead sources |

---

## 3. Complete Source Structure

```
app2/
├── backend/                              # FastAPI backend (main server)
│   └── app/
│       ├── main.py                       # App entry — registers all routers
│       ├── config.py                     # ALL configuration @ 800+ lines
│       ├── supabase_client.py            # Thread-safe Supabase connection pool
│       ├── routes/
│       │   ├── scraper.py                # POST /api/scrape, GET /api/jobs
│       │   ├── companies.py              # Company CRUD
│       │   ├── data.py                   # GET /api/data, export CSV/JSON
│       │   ├── ai.py                     # AI insights endpoints
│       │   └── sse.py                    # Real-time progress streaming
│       ├── services/
│       │   ├── orchestrator.py           # 3-phase pipeline controller
│       │   ├── scrapy_bridge.py          # Subprocess bridge to Scrapy
│       │   ├── enrichment.py             # Rule-based sentiment/category (FREE)
│       │   ├── intelligence.py           # Single unified AI call
│       │   ├── ai_engine.py              # Dual LLM provider (EYQ + Gemini)
│       │   ├── dedup.py                  # Persistent SHA-256 dedup
│       │   ├── db_resilience.py          # Auto-retry, reconnect for Supabase
│       │   └── progress.py              # SSE event manager
│       └── utils/
│           ├── text.py                   # Content quality scoring
│           ├── date_parser.py            # Date normalization
│           └── article_extractor.py      # Full article text extraction
│
├── new_sources/                          # Scrapy scraping engine
│   ├── run.py                            # CLI entry point
│   ├── config.py                         # Source URLs, search queries
│   ├── mega_scraper/                     # Scrapy project
│   │   ├── settings.py                   # Concurrency, timeouts, pipelines
│   │   ├── middlewares.py                # AntiBotMiddleware, SmartRetryMiddleware
│   │   ├── pipelines.py                  # DeduplicationPipeline, JsonOutputPipeline
│   │   ├── items.py                      # ScrapedItem schema
│   │   └── spiders/                      # 11 domain-specific spiders
│   │       ├── news_spider.py            # Google News RSS, Bing News
│   │       ├── financial_spider.py       # SEC EDGAR, Yahoo Finance
│   │       ├── social_spider.py          # Reddit, HackerNews, forums
│   │       ├── twitter_spider.py         # Nitter instances (6-layer fallback)
│   │       ├── youtube_spider.py         # YouTube search API
│   │       ├── legal_spider.py           # CourtListener, SEC enforcement
│   │       ├── market_spider.py          # Wikipedia, competitor pages
│   │       ├── people_spider.py          # Executive profiles
│   │       ├── tech_spider.py            # GitHub, StackOverflow, arXiv
│   │       ├── reviews_spider.py         # App Store, Play Store
│   │       └── instagram_spider.py       # Instagram viewers (limited)
│   ├── api_scrapers/
│   │   └── api_runner.py                 # GDELT, HN, Reddit, Wikipedia, NewsAPI
│   └── ai_agents/
│       ├── smart_discovery_agent.py      # Company alias/subsidiary discovery
│       ├── adaptive_extraction_agent.py  # AI fallback for failed selectors
│       └── source_health_agent.py        # Source uptime tracking
│
├── frontend/                             # React + Vite dashboard
│   └── src/
│       ├── App.jsx                       # Main UI component
│       ├── api.js                        # Backend API client
│       ├── main.jsx                      # React entry
│       └── index.css                     # Styles
│
├── scrape.sh                             # Main CLI: bash scrape.sh "Apple" --days 7 --ai
├── start.sh / stop.sh                    # Service lifecycle
├── post_process.py                       # JSON → enrich → CSV → AI
├── merge_to_csv.py                       # Merge JSON → combined CSV
├── supabase_schema.sql                   # Database schema (4 tables)
└── terminal.sh                           # 19,421 bytes — Rich terminal dashboard
```

---

## 4. Technology Stack

| Layer | Technology | Version |
|-------|------------|---------|
| Backend | FastAPI + Uvicorn | ≥0.115 |
| Scraping | Scrapy | ≥2.14 |
| API Scraping | httpx | ≥0.27 |
| Database | Supabase (PostgreSQL) | Cloud |
| AI (Primary) | EYQ Azure OpenAI | GPT-5, GPT-5-mini |
| AI (Fallback) | Google Gemini | 2.0-flash, 2.5-flash, 1.5-flash |
| Frontend | React 18 + Vite 6 | Latest |
| Real-time | Server-Sent Events | Native |
| Dedup | SHA-256 hashing | 3-layer system |

---

## 5. Three-Phase Pipeline

### Phase 1+2: SCRAPE + ENRICH (Parallel)

```python
# services/orchestrator.py
def run_scrape_job(job_id, company_name, segments, date_from, date_to):
    with ThreadPoolExecutor(max_workers=6) as pool:
        futures = {
            pool.submit(_scrape_segment, segment, company_name, ...): segment
            for segment in segments
        }
    # Each _scrape_segment does:
    # 1. scrapy_bridge.run_scrapy_segment() → subprocess → Scrapy spiders
    # 2. Quality filter: score_content_quality() >= 15 (word count + length + keywords)
    # 3. Cross-segment URL dedup (in-memory set per job)
    # 4. DB dedup: check local hash_store.json → check Supabase unique index
    # 5. enrichment.enrich_items() → sentiment + category + summary (0 tokens)
    # 6. Batch insert to Supabase (50 rows/batch, 3 retries with backoff)
    
    # Phase 3: AI Intelligence (if >= 5 new items)
    if total_new_items >= 5:
        _run_ai_intelligence(company_id, job_id)
```

### Scrapy Bridge

```python
# services/scrapy_bridge.py
def run_scrapy_segment(segment, company_name, date_from, date_to):
    # 1. Clean OLD output files for this company
    for f in glob(f"new_sources/output/{company_name.lower()}_*"):
        os.remove(f)
    
    # 2. Run Scrapy as subprocess
    result = subprocess.run(
        ["python3", "run.py", company_name,
         "--segments", segment_to_scrapy_name[segment],
         "--scrapy-only"],
        cwd="new_sources/",
        timeout=480  # 8-minute timeout per segment
    )
    
    # 3. Read output JSON files
    items = []
    for json_file in glob(f"new_sources/output/{company_name.lower()}_*.json"):
        with open(json_file) as f:
            items.extend(json.load(f))
    
    return items
```

---

## 6. Scrapy Scraping Engine

### 6.1 Spider Configuration

| Spider | Sources | Key Techniques |
|--------|---------|---------------|
| `mega_news` | Google News RSS, Bing News API | RSS parsing, API JSON |
| `mega_financial` | SEC EDGAR, Yahoo Finance, MarketWatch, finviz | API + HTML parsing |
| `mega_social` | Reddit search (.json), HackerNews Algolia | Public JSON APIs |
| `mega_twitter` | 6 Nitter instances with cascading fallback | Instance rotation |
| `mega_youtube` | YouTube search, channel pages | HTML parsing |
| `mega_legal` | CourtListener, SEC enforcement actions | API + RSS |
| `mega_market` | Wikipedia API, competitor analysis | MediaWiki API |
| `mega_people` | Company "about/leadership" pages | CSS selectors |
| `mega_tech` | GitHub search, StackOverflow, arXiv | REST APIs |
| `mega_reviews` | App Store, Play Store, Trustpilot, G2 | HTML + API |
| `mega_instagram` | Instagram viewer proxies | Highly unreliable |

### 6.2 Scrapy Settings (actual)
```python
CONCURRENT_REQUESTS = 20                  # Global max
CONCURRENT_REQUESTS_PER_DOMAIN = 3        # Polite per-domain
DOWNLOAD_DELAY = 0.8                      # 800ms between requests
DOWNLOAD_TIMEOUT = 25                     # 25s per request
AUTOTHROTTLE_ENABLED = True               # Adapts to server speed
AUTOTHROTTLE_START_DELAY = 1
AUTOTHROTTLE_MAX_DELAY = 10
DEPTH_LIMIT = 2                           # No deep crawling
MEMUSAGE_LIMIT_MB = 512                   # Memory limit
ROBOTSTXT_OBEY = False                    # For scraping
```

---

## 7. API Scrapers

```python
# api_scrapers/api_runner.py
GDELT:       httpx.get("https://api.gdeltproject.org/api/v2/doc/doc?query={company}...")
HackerNews:  httpx.get("https://hn.algolia.com/api/v1/search?query={company}...")
Reddit:      httpx.get("https://www.reddit.com/search.json?q={company}&sort=new&limit=100")
Wikipedia:   httpx.get("https://en.wikipedia.org/api/rest_v1/page/summary/{company}")
NewsAPI:     httpx.get("https://newsapi.org/v2/everything?q={company}&apiKey={key}")
```

---

## 8. AI Agents

### SmartDiscoveryAgent
**When:** Before spiders start  
**What:** 1 AI call to get company metadata  
**Cache:** `output/discovery_cache.json`  
**Output example:**
```json
{
    "aliases": ["EY", "Ernst & Young", "E&Y"],
    "ticker": "EY",
    "competitors": ["Deloitte", "PwC", "KPMG", "Accenture"],
    "search_queries": {
        "news": ["EY audit scandal", "Ernst Young consulting deal"],
        "financial": ["EY revenue 2025", "Ernst Young annual report"]
    }
}
```

### SourceHealthAgent
**When:** Pre-run + post-run  
**Rules:**
- 2+ consecutive failures → `"degraded"`
- 5+ consecutive failures → `"dead"` (auto-disabled)
- Any success → resets counter to `"active"`

---

## 9. Phase 2: Enrichment (Zero Tokens)

### Sentiment Scoring
```python
NEGATIVE_KEYWORDS = [
    "lawsuit", "fraud", "scandal", "investigation", "penalty", "layoff",
    "crash", "plunge", "crisis", "boycott", "allegation", "disaster",
    "bankruptcy", "recall", "violation", "breach", "hack", "theft"
]  # 60+ keywords

POSITIVE_KEYWORDS = [
    "growth", "profit", "innovation", "partnership", "award", "expansion",
    "praised", "achievement", "sustainable", "outstanding", "milestone",
    "breakthrough", "launch", "record", "upgrade", "investment"
]  # 60+ keywords

def score_sentiment(title, content):
    text = (title + " " + content).lower()
    neg = sum(1 for k in NEGATIVE_KEYWORDS if k in text)
    pos = sum(1 for k in POSITIVE_KEYWORDS if k in text)
    if neg > pos + 1: return "negative"
    if pos > neg + 1: return "positive"
    if neg > 0 and pos > 0: return "mixed"
    return "neutral"
```

### Category Derivation (segment + keyword mapping)
```python
CATEGORY_RULES = {
    ("financial", "SEC"): "regulatory_filing",
    ("financial", "earnings"): "earnings",
    ("legal_regulatory", "patent"): "patent",
    ("legal_regulatory", "lawsuit"): "litigation",
    ("news_media", "acquisition"): "m&a",
    ("people_leadership", "CEO"): "executive",
    ("tech_engineering", "github"): "open_source",
}
```

---

## 10. Phase 3: AI Intelligence (Single Call)

### Compact Summary Construction
```python
def _build_compact_summary(items):
    # Group by segment, count sentiment, keep top 3 titles
    # Result: ~2KB text like:
    # [News] 45 items (+12 -8 ~25) Headlines: Apple reports record Q4; ...
    # [Financial] 23 items (+15 -2 ~6) Headlines: AAPL beats estimates; ...
    # NEGATIVE HEADLINES: Apple facing antitrust; Product recall for...
```

### Single Prompt (actual)
```
Analyze this company intelligence data and return a JSON object with:
1. "entities": [{name, type (PERSON/ORG/AMOUNT), context}]
2. "risk": {overall_score (0-100), level (low/medium/high/critical), factors: []}
3. "anomalies": [{type (spike/drop/pattern), severity, description}]
4. "sentiment_trends": {overall_sentiment, segment_analysis: [{segment, sentiment, ...}]}
5. "executive_briefing": {summary (2-3 sentences), key_findings: [], recommended_actions: []}
6. "competitors": [{name, relationship (direct/indirect), context}]

DATA:
{compact_summary}

Return ONLY valid JSON. No markdown or explanation.
```

### Token Comparison
| Approach | API Calls | Tokens | Cost |
|----------|:---------:|:------:|:----:|
| Old (7 separate calls) | ~35 | ~48,000 | ~$2.40 |
| **New (1 unified call)** | **1** | **~2,000** | **~$0.10** |
| **Savings** | **97%** | **96%** | **96%** |

---

## 11. AI Engine

```python
# services/ai_engine.py
def _generate(prompt, task="reasoning"):
    # Try EYQ first
    models = {"fast": "gpt-5-mini", "reasoning": "gpt-5", "extraction": "gpt-4.1-mini"}
    try:
        return _call_eyq(prompt, model=models[task])
    except:
        pass
    
    # Fallback to Gemini (cascade)
    for model in ["gemini-2.0-flash", "gemini-2.5-flash", "gemini-1.5-flash"]:
        try:
            return _call_gemini(prompt, model=model)
        except:
            continue
    
    raise RuntimeError("All AI providers failed")
```

---

## 12. Deduplication System

```
Layer 1: IN-BATCH → SHA256(source_url + title) → drop dups within same batch
Layer 2: LOCAL STORE → hash_store.json → checked BEFORE DB (fast, zero network)
Layer 3: DATABASE → UNIQUE INDEX on (company_id, content_hash) in Supabase
```

---

## 13. Real-Time Progress (SSE)

```python
# Backend: services/progress.py
class ProgressManager:
    def emit(self, job_id, event_type, data):
        # Store in memory queue
        self._queues[job_id].put({"event": event_type, "data": data})
    
    async def stream(self, job_id):
        # SSE generator
        while True:
            event = self._queues[job_id].get(timeout=3)
            yield f"event: {event['event']}\ndata: {json.dumps(event['data'])}\n\n"

# Frontend: App.jsx
const evtSource = new EventSource(`/api/jobs/${jobId}/stream`);
evtSource.addEventListener("segment_complete", (e) => {
    const data = JSON.parse(e.data);
    updateProgressUI(data.segment, data.items_found, data.new_items);
});
```

---

## 14. Database Schema (Supabase)

```sql
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    normalized_name TEXT UNIQUE NOT NULL,
    metadata JSONB, created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE scrape_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id),
    company_name TEXT, segments TEXT[], status TEXT DEFAULT 'pending',
    date_from TIMESTAMPTZ, date_to TIMESTAMPTZ,
    progress JSONB, created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE scraped_data (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id),
    job_id UUID REFERENCES scrape_jobs(id),
    segment TEXT, source_platform TEXT, source_url TEXT,
    content_hash TEXT, title TEXT, content TEXT,
    ai_summary TEXT, ai_category TEXT, ai_sentiment TEXT,
    scraped_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE(company_id, content_hash)
);

CREATE TABLE ai_insights (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id),
    job_id UUID REFERENCES scrape_jobs(id),
    insight_type TEXT, content TEXT, data_points INT,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 15. Backend API

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/scrape` | Start scrape job: `{company_name, segments[], date_from, date_to}` |
| GET | `/api/jobs` | List all jobs |
| GET | `/api/jobs/{id}/stream` | SSE event stream |
| GET | `/api/data/{company_id}` | Get scraped items (filters: segment, sentiment) |
| GET | `/api/data/{company_id}/export?format=csv` | CSV export |
| GET | `/api/insights/{company_id}` | All AI insights |
| GET | `/api/ai/risk/{company_id}` | Risk score (0-100) |
| GET | `/api/ai/briefing/{company_id}` | Executive briefing |
| POST | `/api/ai/query` | Natural language question about data |

---

## 16. Frontend Dashboard

```
┌──────────────────────────────────────────────────────────┐
│ Company: [Dropdown ▼]  Segments: [✓News ✓Financial ...]  │
│ Date Range: [2026-04-01] to [2026-04-09]                 │
│ [🚀 Start Scrape]                                        │
├──────────────────────────────────────────────────────────┤
│ Progress: ████████░░░░░░░░ 45%  (Phase 2: Enriching...)  │
│ News: 45 items | Financial: 23 | Social: 67 | Legal: 12 │
├──────────────────────────────────────────────────────────┤
│ Results Table (sortable, filterable)                      │
│ Title | Source | Segment | Sentiment | Category | Date   │
├──────────────────────────────────────────────────────────┤
│ [Export CSV] [Export JSON]                                │
└──────────────────────────────────────────────────────────┘
```

---

## 17. Anti-Bot & Resilience

### AntiBotMiddleware
- Rotates User-Agent from 30+ real browser strings
- Randomizes Referer (Google/Bing/DuckDuckGo/Yahoo)
- Sets all realistic headers: Sec-Fetch-*, Cache-Control, Accept-Language

### SmartRetryMiddleware
- Exponential backoff: `2^retry * random(0.5, 1.5)` seconds
- Retries on 429, 403, 500-504
- Max 2 retries per request

### DB Resilience
- `BoundedSemaphore(DB_MAX_PARALLEL_OPS)` prevents overwhelming Supabase
- Auto-retry on transient errors (timeout, connection reset)
- Auto-reconnect via `reset_supabase()`
- Thread-safe: `threading.local()` per-thread clients

---

## 18. Configuration

```python
# Key environment variables
AI_PROVIDER = "eyq"                      # Primary: "eyq" or "gemini"
EYQ_INCUBATOR_ENDPOINT = "..."           # Azure OpenAI endpoint
EYQ_INCUBATOR_KEY = "..."                # API key
GPT_MODEL_REASONING = "gpt-5"            # For complex analysis
GPT_MODEL_FAST = "gpt-5-mini"            # For simple tasks
GEMINI_API_KEY = "..."                   # Fallback provider
SUPABASE_URL = "..."                     # Database
SUPABASE_SERVICE_ROLE_KEY = "..."        # Service role key
```

---

## 19. Scraped Data Examples

| Company | Data Points | File Size | Key Findings |
|---------|:-----------:|:---------:|-------------|
| Apple | 5,500+ | 5.5 MB | Antitrust probe, record Q4, M4 MacBook launch |
| Adani | 5,000+ | 5.0 MB | Cement subsidiary focus, ESG concerns |
| Ernst & Young | 4,200+ | 3.8 MB | Dual name handling, audit practice changes |
| Amazon | 7,900+ | 8.0 MB | Largest dataset, AWS growth, labor issues |

---

## 20. Effects & Metrics

| Metric | Before | After |
|--------|:------:|:-----:|
| Sources per company | 5-10 (manual) | **200+** |
| Time per company | 8-12 hours | **15-30 min** |
| AI tokens per company | ~48,000 | **~2,000 (96%↓)** |
| Deduplication | None | **3-layer SHA-256** |
| Real-time feedback | None | **SSE streaming** |
| Source monitoring | None | **Auto-disable dead sources** |

---

## 21. How to Recreate

```bash
# Backend
pip install fastapi uvicorn scrapy httpx supabase python-dotenv
# Frontend
cd frontend && npm install
# Start
bash start.sh
# Scrape
bash scrape.sh "Apple" --days 7 --ai
```

---

*Report prepared for the EY AI Incubator Internship — April 2026*
