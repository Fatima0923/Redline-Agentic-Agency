# Redline — Agentic Creative Ad Agency

**Random Rhythm · Agentic AI Bootcamp Capstone · July 2026**

A production-grade, multi-agent creative advertising system where AI agents replace traditional agency departments. Human Creative Director remains the final approval gate.

---

## What This Is

Redline is not a content generator. It is a brief-driven creative agency that accepts a free-form client brief, diagnoses it, builds a campaign architecture, produces a full multi-format content package, and delivers a branded PDF asset — with a human approval gate at every milestone.

Built on LangGraph subgraphs with real MCP integrations, RAG-grounded reasoning, and a live Slack interrupt/resume pattern.

---

## Architecture

```
[Free-form Brief + Document Upload]
              ↓
    [Intake Agent]
    8 brief types · client readiness · opportunity window
    clarification interrupt if score < 6
              ↓
    [Creative Director approves Engagement Plan]
              ↓
┌─────────────────────────────────────────────┐
│         SUBGRAPH A — STRATEGY               │
│  Research → Creative Intelligence →         │
│  Campaign Architect                         │
│  MCP: tavily_search + tavily_research       │
└─────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│         SUBGRAPH B — CREATIVE               │
│  Strategist → [Content Production Loop]     │
│  Copywriter × N items (concurrent)          │
│  Critic (deterministic scoring + revision)  │
│  Human Approval (Slack interrupt/resume)    │
│  Visual Director (N directions, dual-track) │
│  Asset Packager (46-page branded PDF)       │
└─────────────────────────────────────────────┘
```

### Agent Roster

| Agent | Framework | Model | Role |
|---|---|---|---|
| Intake Agent | LangGraph | DeepSeek | Brief scoring, engagement plan |
| Research Agent | LangGraph + MCP | tavily_search | Trend + audience discovery |
| Creative Intelligence | LangGraph | DeepSeek | Tension mining + contrarian angle |
| Campaign Architect | LangGraph | DeepSeek | 3-phase arc, content sequence |
| Strategist Agent | LangGraph + MCP | tavily_research | Competitive analysis, angle selection |
| Copywriter Agent | LangGraph | OpenAI GPT-4o | 5 formats, RAG-grounded, concurrent |
| Critic Agent | LangGraph | DeepSeek | Compliance gate, Q metric, revision loop |
| Visual Director | LangGraph | DeepSeek + GPT Image 1 | N directions, dual-track output |
| Asset Packager | LangGraph | ReportLab | 46-page branded PDF |
| Human Approval | LangGraph interrupt | Slack | Real pause/resume, SQLite checkpointing |

---

![Redline Architecture](architecture_diagram.svg)

## Key Technical Decisions

### Why LangGraph over CrewAI
The pipeline is sequential with conditional branches (Critic pass/fail revision loop) and a real human-in-the-loop interrupt. LangGraph's `add_conditional_edges` and `interrupt()` primitives handle this natively. CrewAI would require simulating this rigidity on top of a framework designed for looser agent collaboration.

### MCP Integration
Two distinct MCP tools, two distinct reasoning purposes:
- `tavily_search` — Research Agent uses this for trend/audience discovery (breadth)
- `tavily_research` — Strategist Agent uses this for competitive analysis (depth)

Both connect via Tavily's remote MCP server (`https://mcp.tavily.com/mcp/`), using `langchain-mcp-adapters` `MultiServerMCPClient`.

### RAG System
- **Vector store:** Supabase pgvector (`text-embedding-3-small`, 1536 dimensions)
- **Document types:** `brand_voice`, `brief`, `brand_document`, `concept_requirement`, `campaign_brief`, `intelligence_brief`, `performance_summary`, `visual_reference`
- **Retrieval:** All 5 reasoning agents query the knowledge base before generating. Fallback to config defaults if no documents ingested.
- **Visual references:** GPT-4o vision extracts structured descriptors from uploaded images on intake. Stored as embeddings, retrieved by Visual Director.

### Human-in-the-Loop
Real LangGraph `interrupt()` — not simulated. Graph genuinely pauses, persists state to SQLite checkpointer, posts a combined organic + ad package to Slack with interactive buttons. `Command(resume=...)` resumes the graph. State persisted to Supabase `pipeline_runs` table across server restarts.

### Quality Metric (Q Score)
```
Q = 0.3×(hook_strength×2) + 0.3×(brand_voice_match×2) 
    + 0.2×(cta_quality×2) + 0.2×Sa
```
Where `Sa = 0` if any compliance violation detected (deterministic regex, 27 patterns), `Sa = 10` if clean. `overall_pass` computed in Python — LLM output not trusted for this boolean.

### Content Production Loop
Campaign Architect produces a content sequence (10-12 items). A dedicated loop node runs Strategist → Copywriter → Critic concurrently per item using `asyncio.to_thread`. Failed items degrade gracefully — successful items continue to packaging. All approved drafts collected into `all_drafts` state before human approval.

---

## Stack

| Layer | Tool |
|---|---|
| Orchestration | LangGraph 1.2.6 |
| Reasoning LLM | DeepSeek `deepseek-chat` |
| Creative LLM | OpenAI GPT-4o |
| Image Generation | OpenAI GPT Image 1 |
| Embeddings | OpenAI `text-embedding-3-small` |
| Vector Store | Supabase pgvector |
| Persistence | Supabase PostgreSQL |
| MCP | Tavily remote MCP server |
| Human Approval | Slack bot + FastAPI webhook |
| Checkpointing | SQLite (`langgraph-checkpoint-sqlite`) |
| PDF Generation | ReportLab platypus |
| Observability | LangSmith |
| Frontend | React (Vite) + Tailwind |
| Backend | FastAPI + uvicorn |
| Deployment | Render (backend) + Vercel (frontend) |

---

## Setup

### Prerequisites
- Python 3.11+
- Node.js 22+
- Docker (for containerized deployment)

### Environment Variables
Copy `.env.example` to `.env` and fill in all values:
```
DEEPSEEK_API_KEY=
OPENAI_API_KEY=
TAVILY_API_KEY=
SUPABASE_URL=
SUPABASE_KEY=
SLACK_BOT_TOKEN=
SLACK_CHANNEL_ID=
NGROK_AUTHTOKEN=
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=
LANGCHAIN_PROJECT=redline
PYTHONUTF8=1
```

### Local Development
```bash
# Backend
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
python webhook_server.py

# Frontend (separate terminal)
cd frontend
npm install
npm run dev
```

### Docker
```bash
docker build -t redline .
docker run -p 8000:8000 --env-file .env redline
```

---

## Supabase Schema

Run these in Supabase SQL Editor before first use:

```sql
-- Enable vector extension
create extension if not exists vector;

-- Clients
create table public.clients (
    client_id text primary key,
    display_name text not null,
    niche text,
    content_pillars jsonb default '[]',
    competitors jsonb default '[]',
    platforms jsonb default '{}',
    brand_voice jsonb default '{}',
    concept_brief jsonb default '{}',
    status text default 'active',
    created_at timestamptz default now()
);

-- Document knowledge base
create table public.client_documents (
    id bigint generated always as identity primary key,
    client_id text references public.clients(client_id),
    doc_type text not null,
    source_filename text,
    chunk_text text not null,
    chunk_index int not null,
    embedding vector(1536),
    created_at timestamptz default now()
);
create index on public.client_documents using hnsw (embedding vector_cosine_ops);

-- Content run history
create table public.content_items (
    id bigint generated always as identity primary key,
    client_id text,
    thread_id text,
    status text,
    strategy jsonb,
    draft jsonb,
    critique jsonb,
    critique_score float,
    revision_count int default 0,
    created_at timestamptz default now()
);

-- Pipeline run state
create table public.pipeline_runs (
    thread_id text primary key,
    client_id text,
    status text default 'running',
    completed_nodes jsonb default '[]',
    current_node text,
    interrupt_data jsonb,
    final_state jsonb,
    error text,
    created_at timestamptz default now(),
    updated_at timestamptz default now()
);

-- Strategy shares
create table public.strategy_shares (
    token text primary key,
    thread_id text not null,
    client_id text not null,
    campaign_brief jsonb,
    created_at timestamptz default now(),
    expires_at timestamptz default (now() + interval '48 hours')
);

-- Similarity search function
create or replace function match_client_documents(
    query_embedding vector(1536),
    match_client_id text,
    match_doc_type text default null,
    match_count int default 5
) returns table (
    id bigint, client_id text, doc_type text,
    source_filename text, chunk_text text,
    chunk_index int, similarity float
) language plpgsql stable as $$
begin
    return query
    select cd.id, cd.client_id, cd.doc_type, cd.source_filename,
           cd.chunk_text, cd.chunk_index,
           1 - (cd.embedding <=> query_embedding) as similarity
    from client_documents cd
    where cd.client_id = match_client_id
      and (match_doc_type is null or cd.doc_type = match_doc_type)
    order by cd.embedding <=> query_embedding
    limit match_count;
end; $$;
```

---

## Agent Prompt Design

Each agent follows three principles:

1. **Structured output** — every agent returns strict JSON. `overall_pass` in the Critic is computed in Python from individual scores, not trusted from LLM output. This prevents non-deterministic gate behavior.

2. **RAG-grounded** — every agent retrieves relevant chunks from the client knowledge base before generating. Brand voice, campaign briefs, past performance summaries, and visual references all flow through the same Supabase pgvector retrieval layer.

3. **Graceful degradation** — every node wraps its core logic in try/except. On failure, it returns an `error` key in state rather than crashing the graph. The content production loop collects successful drafts and skips failed items.

---

## What's Planned (Business Phases)

**Phase 1:** Real Instagram publishing, Analytics Ingestion Agent, Creative Memory Controller

**Phase 2:** Concept Studio (human-led moodboard workspace), Psychographic Hook Calibrator (CrewAI), multi-format branching per platform

**Phase 3:** Performance Intelligence feedback loop, Brief Intelligence Score trend, Competitive Gap Alert

**Phase 4:** Client Portal (client-facing workspace with strategy room, feedback threads, Calendly integration)

---

## Author

**Dr. Fatima Habib**
Assistant Professor, Data Analytics — Lahore School of Economics
PhD, Management Sciences (Computational Marketing, NLP) — FAST-NUCES
[LinkedIn](https://www.linkedin.com/in/fatima-habib-05bb213a/) · [GitHub](https://github.com/fatima0923) · [Medium](https://medium.com/@fatima.habib0923)

*Built as part of the Agentic AI Bootcamp (atomcamp) · July 2026*
*Sub-brand of Random Rhythm — executive education and AI tools*
