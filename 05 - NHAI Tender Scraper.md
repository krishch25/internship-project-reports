# NHAI Tender Scraper & Dashboard — Comprehensive Project Report

**Project Name:** NHAI Tender Intelligence System  
**Developer:** Krish Choudhary  
**Organization:** Ernst & Young — AI Incubator Division  
**Date:** April 2026  
**Status:** Completed (Deployed)  
**Source Location:** `/Users/krishchoudhary/GITHUB/SCRAPY/scrapy/nhai/`

---

## 1. Executive Summary

A complete government tender intelligence system for NHAI (National Highways Authority of India) that scrapes from two official sources (`nhai.gov.in` API and `etenders.gov.in` HTML), deduplicates across sources, auto-categorizes into Works/Consultancy/Services/Goods, extracts location data from reference numbers, calculates urgency, and serves everything through a professional live dashboard with auto-refresh and AI-powered per-tender analysis.

---

## 2. Problem Statement

### Domain: Government Procurement Intelligence

NHAI publishes tenders across multiple portals. EY advisory teams bidding on ₹100+ crore infrastructure contracts need:
- Unified view across all sources
- Instant categorization and location extraction
- Urgency alerts for imminent deadlines
- AI-powered eligibility and risk analysis per tender

---

## 3. Complete Source Structure

```
nhai/
├── server.py                   # 683 lines — FastAPI server + embedded HTML dashboard
├── run.py                      # 17,120 bytes — CLI entry point
├── config.py                   # 8,017 bytes — Configuration & source URLs
├── fetch_and_analyze.py        # 27,895 bytes — Standalone pipeline
├── requirements.txt            # scrapy, httpx, fastapi, playwright
├── scrapy.cfg                  # Scrapy project config
├── nhai_scraper/
│   ├── settings.py             # Scrapy settings
│   ├── middlewares.py          # UA rotation, retry logic
│   ├── pipelines.py            # JSON output, dedup
│   ├── items.py                # TenderItem definition
│   └── spiders/
│       ├── etenders_spider.py  # NIC eProcurement (primary)
│       └── nhai_spider.py      # nhai.gov.in (fallback)
├── utils/
│   ├── enrichment.py           # Tender data enrichment
│   ├── deduplication.py        # Hash-based dedup
│   └── ai_summary.py           # AI-powered tender summarization
├── output/                     # JSON output files (timestamped + latest)
├── start.sh / end.sh           # Service lifecycle scripts
├── live_pipeline_sync.sh       # Continuous pipeline sync
└── start_dashboard.sh          # Dashboard launcher
```

---

## 4. Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Server | FastAPI + Uvicorn | REST API + HTML dashboard |
| NHAI Scraping | httpx POST | Official NHAI REST API |
| eTenders Scraping | httpx GET + regex | HTML table parsing |
| Scrapy Spiders | Scrapy framework | Alternative spider-based scraping |
| AI Analysis | Gemini / EYQ | Per-tender AI summaries |
| Data Storage | JSON files | Timestamped snapshots |
| Dashboard | Server-rendered HTML + JS | Professional live UI |

---

## 5. Data Pipeline — Complete Implementation

### 5.1 NHAI Official API

```python
# server.py — fetch_nhai_api()
def fetch_nhai_api() -> list:
    resp = httpx.post("https://nhai.gov.in/nhai/api/tenderlist", data={
        "language": "en", "index": "0", "totalrecord": "500",
        "tender_no": "", "title": "",
    }, timeout=30)
    data = resp.json()
    return data.get("list", []) if data.get("_resultflag") == 1 else []
```

Returns structured JSON with fields: `id`, `tender_no`, `title`, `publish_date`, `bid_submission_end_date`, `bid_opening_date`.

### 5.2 eTenders NIC Portal

```python
# server.py — fetch_etenders()
def fetch_etenders() -> list:
    client = httpx.Client(timeout=30, follow_redirects=True, headers={
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
    })
    resp = client.get("https://etenders.gov.in/eprocure/app?page=FrontEndListTendersbyDate&service=page")
    html = resp.text
    
    # Parse HTML tables with regex
    rows = re.findall(r"<tr[^>]*>(.*?)</tr>", html, re.DOTALL)
    tenders = []
    for row in rows:
        cells = re.findall(r"<td[^>]*>(.*?)</td>", row, re.DOTALL)
        # Filter: only NHAI rows, extract href, parse dates
        # Handle multiple date formats: dd-MMM-yyyy, dd-MM-yyyy, yyyy-MM-dd
```

### 5.3 Processing Pipeline

```python
def process_all(nhai_raw, etenders_raw):
    now = datetime.now()
    tenders = []
    seen = set()  # For dedup across sources
    
    # Process NHAI API data first (priority source)
    for t in nhai_raw:
        ref = t.get("tender_no", "").strip()
        seen.add(ref.lower())  # Mark as seen
        tenders.append({
            "tender_id": str(t.get("id", "")),
            "reference_no": ref,
            "title": t.get("title", ""),
            "tender_category": _cat(title),      # Auto-categorize
            "location": _loc(ref, title),          # Extract location
            "days_remaining": _days(deadline, now), # Calculate urgency
            "urgent": days is not None and 0 <= days <= 7,
            "status": "active" if days >= 0 else "closed",
            "source_platform": "nhai_official",
        })
    
    # Process eTenders data (skip duplicates)
    for t in etenders_raw:
        ref = t.get("ref_no", "").strip()
        if ref.lower() in seen:  # DEDUP: skip if already from NHAI API
            continue
        seen.add(ref.lower())
        # ... same processing
    
    # Sort: active first, then by deadline
    tenders.sort(key=lambda t: (0 if t["status"] == "active" else 1, t.get("submission_deadline") or "9999"))
    return tenders
```

### 5.4 Auto-Categorization Logic

```python
def _cat(title):
    t = title.lower()
    if any(k in t for k in ["construction", "widening", "strengthening", "repair",
            "bridge", "highway", "road", "toll", "flyover"]): return "Works"
    if any(k in t for k in ["consultancy", "consultant", "supervision",
            "advisory", "dpr", "feasibility", "survey", "design"]): return "Consultancy"
    if any(k in t for k in ["vehicle", "hiring", "manpower", "security",
            "housekeeping", "cleaning", "catering", "transport"]): return "Services"
    if any(k in t for k in ["supply", "procurement", "purchase",
            "equipment", "material", "furniture"]): return "Goods"
    return "Works"  # Default
```

### 5.5 Location Extraction

```python
def _loc(ref, title):
    # Try reference number patterns: PIU-Bihar, RO-Chennai, PD-Gujarat
    m = re.search(r"(?:PIU|RO|PD)[-/]([A-Za-z]+)", ref, re.I)
    if m: return m.group(1)
    
    # Fallback: search title for state names
    for state in ["Bihar", "Rajasthan", "Maharashtra", "Gujarat", "Tamil Nadu",
                   "Karnataka", "Kerala", "Andhra Pradesh", "Telangana",
                   "Uttar Pradesh", "Madhya Pradesh", "West Bengal", "Odisha",
                   "Punjab", "Haryana", "Jharkhand", "Delhi"]:  # 20 states
        if state.lower() in title.lower():
            return state
    return ""
```

---

## 6. AI-Powered Tender Analysis

### 6.1 Per-Tender AI Summary (on demand)

```python
# POST /api/tender/{tender_id}/ai_summary
def api_tender_ai_summary(tender_id):
    from utils.ai_summary import generate_tender_summary
    tender = find_tender(tender_id)
    summary = generate_tender_summary(tender)
    
    tender["ai_summary"] = summary.get("summary", "")
    tender["ai_requirements"] = summary.get("requirements", [])
    tender["ai_eligibility"] = summary.get("eligibility_criteria", [])
    tender["ai_checklist"] = summary.get("documents_checklist", [])
    tender["ai_bid_steps"] = summary.get("bid_preparation_steps", [])
    tender["ai_urgency"] = summary.get("urgency", "unknown")
    tender["ai_risks"] = summary.get("risk_factors", [])
```

### 6.2 AI Data Preservation
When refreshing data, existing AI analysis is preserved:
```python
# Carry forward AI data from previous refresh
ai_data_map = {t["tender_id"]: t for t in existing_tenders if t.get("ai_summary")}
for t in new_tenders:
    if t["tender_id"] in ai_data_map:
        for key in ["ai_summary", "ai_requirements", "ai_eligibility", "ai_checklist",
                     "ai_bid_steps", "ai_urgency", "ai_risks"]:
            t[key] = ai_data_map[t["tender_id"]].get(key)
```

---

## 7. Dashboard — Complete HTML/CSS/JS (Server-Rendered)

The entire dashboard is generated as a single HTML string in `server.py` (lines 371-653). Key components:

### 7.1 Dashboard Stats
- 4 metric cards: Total, Active, Expiring Soon (red), Closed
- Category breakdown (Works/Consultancy/Services/Goods) with counts
- Top 10 locations with counts

### 7.2 Tender Cards
- Color-coded urgency: Red (≤3 days), Amber (≤7 days), Green (>7 days), Gray (closed)
- Category badge, reference number, deadline
- Click → detail view with all fields + AI analysis section

### 7.3 Interactive Features
- Tab switching (Active/Closed/All)
- Full-text search (title, reference, location)
- Refresh buttons (with/without AI) with spinner animation
- Per-tender "Generate AI Summary" button
- Auto-polling every 3 seconds during refresh operations

### 7.4 Auto-Refresh Scheduler
```python
def start_scheduler(interval_minutes, with_ai=False):
    def _loop():
        while True:
            time.sleep(interval_minutes * 60)
            with _refresh_lock:
                do_refresh(with_ai=with_ai)
    threading.Thread(target=_loop, daemon=True).start()
```

---

## 8. API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Full HTML dashboard |
| `/api/tenders` | GET | All tenders + stats JSON |
| `/api/refresh?ai=true` | POST | Background refresh (optional AI) |
| `/api/tender/{id}` | GET | Single tender detail |
| `/api/tender/{id}/ai_summary` | POST | Generate AI summary for one tender |

---

## 9. Effects

| Metric | Manual Process | With This System |
|--------|:-------------:|:----------------:|
| Source coverage | 1 portal at a time | **2 sources merged** with dedup |
| Monitoring frequency | 1-2x/day (manual) | **Configurable auto-refresh** |
| Categorization | Manual reading | **Instant** keyword-based |
| Urgency tracking | Calendar checks | **Automatic** with color badges |
| Location extraction | Manual | **Regex + state name matching** |
| AI analysis | Not available | **Per-tender** summaries, eligibility, risks |
| Time to intelligence | 30-60 minutes | **< 30 seconds** |

---

## 10. How to Recreate

```bash
pip install fastapi uvicorn httpx scrapy
# Create server.py with data pipeline + dashboard HTML
python server.py --port 8050 --auto-refresh 30
```

---

*Report prepared for the EY AI Incubator Internship — April 2026*
