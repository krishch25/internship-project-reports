# Tender Intelligence Platform — Comprehensive Project Report

**Project Name:** Tender Intelligence Platform — Full-Stack Monorepo  
**Developer:** Krish Choudhary  
**Organization:** Ernst & Young — AI Incubator Division  
**Date:** April 2026  
**Status:** Active Development (Infrastructure Ready)  
**Source Location:** `/Users/krishchoudhary/GITHUB/SCRAPY/tender-platform/`

---

## 1. Executive Summary

The Tender Intelligence Platform is a **production-grade, 3-service monorepo** that elevates the NHAI Tender Scraper into an enterprise platform. It orchestrates an **MCP Gateway** (AI middleware, port 8100), a **Python Pipeline Worker** (scraping + data processing, port 8200), and a **Next.js Web Dashboard** (port 3000) — all sharing a Supabase database. The platform features a 534-line admin launch console (`start.sh`) with ASCII art, 5-phase startup, color-coded logging, real-time health monitoring, and graceful shutdown management.

---

## 2. Architecture

```
tender-platform/
├── apps/
│   ├── web/              # Next.js 14 Frontend (port 3000)
│   │   ├── .env.local    # NEXT_PUBLIC_SUPABASE_URL, MCP_SERVER_URL, OPENAI_API_KEY
│   │   └── (Next.js app with Supabase client, PDF viewer)
│   ├── worker/           # FastAPI Pipeline Worker (port 8200)
│   │   ├── .env          # SUPABASE_URL, MCP_SERVER_URL, SCRAPY_CONCURRENT_REQUESTS
│   │   └── app/          # FastAPI app with Scrapy integration
│   └── mcp/              # MCP Gateway (port 8100)
│       ├── .env          # EY_API_KEY, EY_ENDPOINT, REDIS_URL, PII_SCRUBBER_ENABLED
│       └── src/          # Full MCP server (same as EY Advanced MCP Server)
├── packages/             # Shared TypeScript/Python packages
├── supabase/             # Database migrations & schema
├── start.sh              # 534 lines — Admin Launch Console
├── stop.sh               # Graceful shutdown
└── status.sh             # Health dashboard
```

---

## 3. Admin Launch Console (start.sh) — 534 Lines

The startup script is a production-grade DevOps tool:

### Phase 1: System Diagnostics (line 200-261)
Checks: Node.js, npm, Python 3.11, pip, Supabase CLI, Tesseract OCR  
Each check reports version + pass/fail with color-coded output.

### Phase 2: Environment Setup (line 263-366)
Auto-generates `.env` files for all 3 services if missing, with secure local development defaults including Supabase demo JWT tokens.

### Phase 3: Dependency Verification (line 368-401)
Verifies node_modules, PDF.js worker, Python packages for both Worker and MCP services.

### Phase 4: Service Launch (line 403-465)
Starts MCP Gateway → Worker → Next.js sequentially with PID tracking:
```bash
# MCP Gateway
cd "$MCP_DIR" && $PYTHON3 -m src.server_sse 2>&1 &
echo "$!" > "$PID_DIR/mcp.pid"

# Worker
cd "$WORKER_DIR" && $PYTHON3 -m uvicorn app.main:app --host 0.0.0.0 --port 8200 --reload &
echo "$!" > "$PID_DIR/worker.pid"

# Next.js
cd "$WEB_DIR" && npx next dev --port 3000 &
echo "$!" > "$PID_DIR/web.pid"
```

### Phase 5: Live Dashboard (line 467-534)
- Service status table with ports and PIDs
- Background health monitor every 30 seconds
- HTTP probe: `curl -sf http://localhost:8200/health`
- Unified log tailing from all 3 services
- Graceful shutdown on Ctrl+C (SIGINT/SIGTERM trap)

### Color Scheme
```bash
FG_PURPLE   # MCP Gateway logs
FG_TEAL     # Worker logs  
FG_GOLD     # Web Dashboard logs
FG_GREEN    # Success messages
FG_RED      # Failures
FG_PINK     # Health check headers
```

---

## 4. Environment Variables (Auto-Generated)

### Web (.env.local)
```bash
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...(local dev JWT)
MCP_SERVER_URL=http://localhost:8100
WORKER_URL=http://localhost:8200
OPENAI_API_KEY=  # User fills in
```

### Worker (.env)
```bash
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_SERVICE_ROLE_KEY=eyJ...(local dev JWT)
MCP_SERVER_URL=http://localhost:8100
WORKER_PORT=8200
SCRAPY_CONCURRENT_REQUESTS=16
SCRAPY_DOWNLOAD_DELAY=0.5
```

### MCP (.env)
```bash
EY_API_KEY=        # User fills in
EY_ENDPOINT=       # User fills in
EY_API_VERSION=2024-08-01-preview
EY_DEPLOYMENT_GPT4O=gpt-4o
REDIS_URL=redis://localhost:6379/0
CACHE_ENABLED=false
PII_SCRUBBER_ENABLED=false
EY_SSE_PORT=8100
```

---

## 5. How the Services Interact

```
Browser (localhost:3000) ──▶ Next.js Frontend
    │                              │
    │ Supabase Real-time          │ REST API
    ▼                              ▼
Supabase (port 54321) ◀── FastAPI Worker (port 8200)
    ▲                              │
    │ Database queries            │ AI requests
    │                              ▼
    └────────────────── MCP Gateway (port 8100)
                                   │
                                   ▼
                          Azure OpenAI (EY)
```

---

## 6. Effects vs Standalone Scraper

| Metric | NHAI Standalone | Tender Platform |
|--------|:--------------:|:---------------:|
| Architecture | Single Python script | **3-service monorepo** |
| AI | Direct API calls | **MCP Gateway** (routing, caching, PII) |
| Frontend | Server-rendered HTML | **Next.js** + Supabase real-time |
| Deployment | Manual | **One-command** `./start.sh` |
| Health monitoring | None | **30-second probes** + HTTP checks |
| Shutdown | Kill manually | **Graceful PID-based** cleanup |

---

*Report prepared for the EY AI Incubator Internship — April 2026*
