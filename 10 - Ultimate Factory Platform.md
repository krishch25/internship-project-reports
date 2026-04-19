# Ultimate Factory Platform — Comprehensive Project Report

**Project Name:** Ultimate Factory — Next-Gen Agentic AI Software Factory  
**Developer:** Krish Choudhary  
**Organization:** Ernst & Young — AI Incubator Division  
**Date:** April 2026  
**Status:** Active Development (Architecture Defined, Dependencies Locked)  
**Source Location:** `/Users/krishchoudhary/GITHUB/factory/ey_incubator/ULTIMATE_FACTORY/`

---

## 1. Executive Summary

The Ultimate Factory is the **next-generation evolution** of the AI Software Factory. While v1 creates single transformation algorithms via subprocess execution, the Ultimate Factory is a **full platform** where AI agent teams build AI applications. It features multi-provider LLM support (6 providers via LiteLLM), Docker-based sandboxed execution, ChromaDB vector memory for cross-project learning, FastAPI + WebSocket real-time monitoring, SQLAlchemy + Alembic database migrations, and structured observability via `structlog`.

---

## 2. Source Structure

```
ULTIMATE_FACTORY/
├── pyproject.toml              # 71 lines — Complete dependency manifest
├── platform/
│   ├── agents/                 # AI agent implementations
│   │   ├── analyzer.py         # Lead Data Architect
│   │   ├── coder.py            # Expert Python Engineer
│   │   ├── evaluator.py        # Security & QA Reviewer
│   │   └── evolution.py        # Refinement Engine
│   ├── orchestration/          # LangGraph workflow engine
│   │   ├── graph.py            # StateGraph definition
│   │   └── state.py            # AgentState TypedDict
│   ├── execution/              # Docker-based sandboxed execution
│   │   └── sandbox.py          # Docker SDK integration
│   ├── memory/                 # ChromaDB vector memory
│   │   ├── store.py            # Embedding storage & retrieval
│   │   └── embeddings.py       # sentence-transformers integration
│   ├── tools/                  # Agent tool registry
│   ├── core/                   # Configuration, state management
│   │   └── config.py           # Pydantic Settings
│   ├── api/                    # FastAPI REST + WebSocket endpoints
│   │   ├── routes.py           # /projects, /runs, /stream
│   │   └── websocket.py        # Real-time agent monitoring
│   ├── observability/          # Structured logging
│   │   └── logging.py          # structlog configuration
│   └── tests/                  # pytest + pytest-asyncio test suite
├── dashboard/                  # Web-based monitoring UI
└── docs/                       # Technical documentation
```

---

## 3. Technology Stack (from pyproject.toml)

### 3.1 Complete Dependency List

| Package | Version | Purpose |
|---------|---------|---------|
| **LLM Providers** | | |
| `anthropic` | ≥0.39.0 | Claude models |
| `openai` | ≥1.57.0 | GPT models |
| `google-genai` | ≥1.1.0 | Gemini models |
| `langchain-openai` | ≥0.3.0 | LangChain OpenAI wrapper |
| `langchain-anthropic` | ≥0.3.0 | LangChain Claude wrapper |
| `litellm` | ≥1.54.0 | Universal proxy (100+ models) |
| **Orchestration** | | |
| `langgraph` | ≥0.2.34 | Cyclic multi-agent workflow |
| `langchain-core` | ≥0.3.0 | Message types, tool schemas |
| **Memory** | | |
| `chromadb` | ≥0.5.0 | Vector database |
| `sentence-transformers` | ≥3.3.0 | Text embeddings |
| **Database** | | |
| `supabase` | ≥2.12.0 | Cloud PostgreSQL |
| `sqlalchemy` | ≥2.0.0 | ORM |
| `alembic` | ≥1.14.0 | Database migrations |
| **Execution** | | |
| `docker` | ≥7.1.0 | Container SDK for sandboxing |
| **Web** | | |
| `fastapi` | ≥0.115.0 | REST API framework |
| `uvicorn` | ≥0.32.0 | ASGI server |
| `websockets` | ≥14.0 | Real-time streaming |
| **Data** | | |
| `pandas` | ≥2.2.0 | Data processing |
| `openpyxl` | ≥3.1.0 | Excel reading |
| `xlsxwriter` | ≥3.2.0 | Excel writing |
| **Utilities** | | |
| `pydantic` | ≥2.9.0 | Data validation |
| `pydantic-settings` | ≥2.6.0 | Env var config |
| `httpx` | ≥0.27.0 | Async HTTP |
| `tenacity` | ≥9.0.0 | Retry with backoff |
| `tiktoken` | ≥0.8.0 | Token counting |
| `python-dotenv` | ≥1.0.0 | .env loading |
| `structlog` | ≥24.0.0 | Structured logging |
| `rich` | ≥13.0.0 | Terminal output |
| **Testing** | | |
| `pytest` | ≥8.3.0 | Test framework |
| `pytest-asyncio` | ≥0.24.0 | Async test support |

---

## 4. Key Architectural Advances Over v1

### 4.1 Multi-Provider LLM Support (6 Providers)

```python
# Via LiteLLM — unified API for all providers:
from litellm import completion

# OpenAI
response = completion(model="gpt-4o", messages=[...])

# Anthropic
response = completion(model="claude-3-5-sonnet", messages=[...])

# Google
response = completion(model="gemini/gemini-2.5-pro", messages=[...])

# Groq (Llama)
response = completion(model="groq/llama-3.3-70b", messages=[...])

# Local Ollama
response = completion(model="ollama/llama3", messages=[...])

# Azure OpenAI (EY)
response = completion(model="azure/gpt-4o", messages=[...], api_base="...")
```

### 4.2 Docker Sandboxed Execution

```python
# execution/sandbox.py
import docker

class DockerSandbox:
    def __init__(self):
        self.client = docker.from_env()
    
    def execute(self, code: str, input_path: str, output_path: str) -> Tuple[bool, str]:
        # Create ephemeral container
        container = self.client.containers.run(
            image="python:3.11-slim",
            command=["python", "/workspace/script.py"],
            volumes={
                input_path: {"bind": "/workspace/input", "mode": "ro"},
                output_path: {"bind": "/workspace/output", "mode": "rw"},
            },
            mem_limit="512m",           # Memory cap
            cpu_period=100000,
            cpu_quota=50000,            # 50% CPU
            network_disabled=True,      # No network access
            remove=True,                # Auto-cleanup
            detach=False,
            timeout=120,                # 2-minute limit
        )
        return "EXECUTION_SUCCESS" in container.decode(), container.decode()
```

### 4.3 ChromaDB Vector Memory

```python
# memory/store.py
import chromadb
from sentence_transformers import SentenceTransformer

class AgentMemory:
    def __init__(self):
        self.chroma = chromadb.PersistentClient(path="./memory_db")
        self.encoder = SentenceTransformer("all-MiniLM-L6-v2")
        self.collection = self.chroma.get_or_create_collection("agent_experiences")
    
    def store(self, experience: str, metadata: dict):
        embedding = self.encoder.encode(experience).tolist()
        self.collection.add(
            embeddings=[embedding],
            documents=[experience],
            metadatas=[metadata],
            ids=[str(uuid4())]
        )
    
    def recall(self, query: str, n_results: int = 5) -> list:
        embedding = self.encoder.encode(query).tolist()
        results = self.collection.query(query_embeddings=[embedding], n_results=n_results)
        return results["documents"][0]
```

### 4.4 Structured Observability (structlog)

```python
# observability/logging.py
import structlog

structlog.configure(
    processors=[
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.add_log_level,
        structlog.processors.StackInfoRenderer(),
        structlog.dev.ConsoleRenderer() if DEV else structlog.processors.JSONRenderer(),
    ]
)

log = structlog.get_logger()

# Usage:
log.info("agent_step_complete", agent="coder", iteration=3, tokens_used=1500, duration_ms=4200)
# Output: 2026-04-19T08:45:00Z [info] agent_step_complete agent=coder iteration=3 tokens_used=1500
```

### 4.5 Database Migrations (Alembic)

```python
# Version-controlled schema evolution:
# alembic revision --autogenerate -m "add classification rules table"
# alembic upgrade head
```

---

## 5. v1 vs Ultimate Factory Comparison

| Capability | AI Software Factory v1 | Ultimate Factory |
|-----------|:---------------------:|:----------------:|
| LLM Providers | 1 (Azure OpenAI) | **6+** via LiteLLM |
| Execution Safety | subprocess + timeout | **Docker containers** |
| Memory | File-based rules | **ChromaDB vector DB** |
| Interface | CLI only | **FastAPI + WebSocket** |
| Logging | print() | **structlog** (structured JSON) |
| Database | Manual SQL | **SQLAlchemy + Alembic** |
| Testing | None | **pytest + pytest-asyncio** |
| Token Tracking | None | **tiktoken** per provider |
| Error Recovery | Basic retry | **tenacity** exponential backoff |
| Config | os.getenv() | **Pydantic Settings** |

---

## 6. How to Recreate

```bash
# 1. Create project
mkdir ultimate-factory && cd ultimate-factory

# 2. Install all dependencies (from pyproject.toml)
pip install langgraph langchain-core anthropic openai google-genai \
    langchain-openai langchain-anthropic litellm \
    chromadb sentence-transformers \
    supabase sqlalchemy alembic \
    docker fastapi uvicorn websockets \
    pandas openpyxl xlsxwriter \
    pydantic pydantic-settings httpx tenacity tiktoken \
    python-dotenv structlog rich pytest pytest-asyncio

# 3. Build components in order:
# core/config.py → agents/ → orchestration/ → execution/ → memory/ → api/ → tests/

# 4. Run
uvicorn platform.api.routes:app --host 0.0.0.0 --port 8300
```

---

*Report prepared for the EY AI Incubator Internship — April 2026*
