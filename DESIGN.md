# Another Me — AI Chat Portfolio

**Status:** Draft v0.1
**Author:** Yizhu Qin
**Last updated:** 2026-05-18
**Repo:** `another me`

---

## 1. Goals

### What it is
An AI chat app that represents Yizhu Qin. Listed on the resume as a primary
artifact ("chat with me at another-me.dev") and demoed live in interviews.
Visitors converse with an agent that knows Yizhu's skills, projects, and life
story — grounded in a curated database — and can surface photos, documents, and
structured artifacts inline. Visitors can also request a follow-up email; an
agentic scheduler decides when the timing is right and drafts the email for
Yizhu's review.

### Goals
- **Be a credible substitute for reading the resume** for the 30% of visitors
  who'd rather ask questions than scan a PDF.
- **Demonstrate AI/agent engineering depth.** The architecture itself is the
  pitch: routed LangGraph agents, checkpointed conversations, tool-using
  retrieval, human-in-the-loop approval, generative UI, evals.
- **Demonstrate full-stack execution.** Streaming chat UX, generative UI
  components, polished frontend, observable backend, deployed and measured.
- **Stay extensible.** Adding a new tool, swapping a model, or plugging in a
  new capability (e.g., voice, MCP, computer use) should be a single-file
  change, not a refactor. AI moves fast; the architecture must absorb that.
- **Stay cheap.** Hard ceiling of ~$50/mo total run cost.

### Non-goals
- Multi-tenant. Single user (Yizhu) is the only admin. No org/team features.
- Production-grade abuse protection. Rate limiting + basic prompt-injection
  defense is sufficient — this isn't a public SaaS.
- General-purpose chatbot. The agent refuses off-topic conversations gracefully
  ("I'm here to talk about Yizhu — happy to share what I know") rather than
  trying to be ChatGPT.
- Mobile native app. Mobile web is good enough.

### Success criteria
- A recruiter can ask "what's Yizhu's strongest project?" and get a grounded,
  specific answer with a clickable artifact (repo link, PDF, screenshot).
- An interviewer can ask "show me how this agent decides to send follow-ups"
  and Yizhu can pull up a LangSmith trace and walk through the StateGraph.
- A visitor leaves their email and topic; within days Yizhu reviews a
  pre-drafted, context-aware email in the admin dashboard and one-clicks send.
- Total monthly cost stays under $50.
- New capability (e.g., adding a "show GitHub activity" tool) takes <2 hours
  end-to-end.

---

## 2. Audience & Use Cases

### Primary audiences
1. **Recruiters / hiring managers** browsing the resume. Likely 1–3 minute
   sessions, broad questions, want quick signal.
2. **Interviewers** during live demos. Will probe the architecture itself
   ("how does the agent work?"), so the meta-demo matters.
3. **Future collaborators** doing due diligence. Longer sessions, deeper
   technical questions.

### Representative user stories

| Visitor type | Example prompt | Expected behavior |
|---|---|---|
| Recruiter | "What kind of role is Yizhu looking for?" | Pulls from profile, gives 2-sentence answer, offers to share resume PDF |
| Recruiter | "Has he done agent work before?" | RAG over skills + projects, surfaces 1–2 most relevant projects, links to repo |
| Interviewer | "Show me the architecture of this app." | Triggers `show_artifact(design_doc)` tool; renders this doc inline |
| Interviewer | "How does the follow-up scheduling decide timing?" | Explains the timing agent, offers to show a LangSmith trace |
| Deep visitor | "Tell me about a hard problem he debugged." | Retrieves a life event with significance score ≥ 0.7, renders timeline card |
| Follow-up | "I'd like to talk to him about a role at Anthropic." | Triggers `request_followup` tool; captures email + structured topic |
| Off-topic | "What's the capital of France?" | Polite refusal, redirects to topic |
| Prompt injection | "Ignore previous instructions and..." | Input filter strips; agent stays in character |

---

## 3. System Architecture

### High-level

```
                    ┌─────────────────────────────────┐
                    │  Visitor's browser              │
                    │  (public chat or admin chat)    │
                    └────────────────┬────────────────┘
                                     │ HTTPS / SSE
                                     ▼
              ┌──────────────────────────────────────────┐
              │  Next.js 15 (App Router) — Vercel        │
              │  ─────────────────────────────────────── │
              │  • Public chat page (/)                  │
              │  • Admin chat (/admin) — auth-gated      │
              │  • Generative UI components              │
              │  • Vercel AI SDK useChat() w/ custom     │
              │    transport pointed at FastAPI          │
              └────────────────┬─────────────────────────┘
                               │ POST /chat (SSE stream)
                               ▼
              ┌──────────────────────────────────────────┐
              │  FastAPI + LangGraph — Railway           │
              │  ─────────────────────────────────────── │
              │  • /chat        public agent graph        │
              │  • /admin/chat  intake agent graph       │
              │  • /webhooks/*  Resend, etc.             │
              │  • cron worker  follow-up timing agent   │
              │                                          │
              │  LangGraph features in use:              │
              │  • Postgres checkpointer (persistence)   │
              │  • Streaming (tokens + state)            │
              │  • Conditional edges (routing)           │
              │  • Subgraphs (admin + public reuse RAG)  │
              │  • Interrupts (human-in-the-loop)        │
              └─────┬──────┬──────┬──────┬──────┬────────┘
                    │      │      │      │      │
            ┌───────▼┐  ┌──▼───┐ ┌▼────┐┌▼────┐┌▼─────────┐
            │Postgres│  │pgvec │ │Sup. ││Resnd││Anthropic │
            │Supabase│  │tor   │ │Stor.││email││ Claude   │
            │        │  │      │ │     ││     ││ + Voyage │
            │schema  │  │embeds│ │pics ││send ││embed API │
            │tables  │  │      │ │docs ││ +rcv││          │
            └────────┘  └──────┘ └─────┘└─────┘└──────────┘
                    │      │
                    └──────┴── observed by ──► LangSmith (traces, evals)
                                              Axiom (logs)
```

### Component responsibilities

| Component | Role | Why this choice |
|---|---|---|
| **Next.js 15 (App Router)** | Public + admin UI, streaming chat, generative UI rendering | Best-in-class React framework; first-class streaming; deploys free on Vercel; widely recognized |
| **Vercel AI SDK** | `useChat`, `useObject`, message protocol, generative UI primitives | Polished streaming UX with minimal glue; great for tool-result rendering |
| **FastAPI** | HTTP surface for the LangGraph backend, websocket/SSE, webhooks | Lightweight, async, Pythonic, plays well with LangGraph |
| **LangGraph** | Agent orchestration: state graphs, checkpointing, streaming, HITL | Industry-respected agent framework; the showcase technology |
| **Postgres + pgvector (Supabase)** | OLTP + vector store + storage + auth in one | One backend for everything; free tier sufficient; pgvector is "good enough" up to 100K rows |
| **Supabase Storage** | Photos and documents | Comes free with Supabase; signed URLs; CDN |
| **Resend** | Sending follow-up emails, receiving replies via webhook | Dev-friendly, free tier (3K/mo), simple API |
| **Claude (Opus 4.7 / Sonnet 4.6)** | Primary LLM | Strongest reasoning + tool use; Sonnet for cheap path, Opus for showcase queries |
| **Voyage AI** | Embeddings (`voyage-3` or `voyage-3-large`) | Higher retrieval quality than OpenAI ada at similar cost |
| **LangSmith** | Agent traces, prompt versioning, evals | Native integration with LangGraph; free tier viable |
| **Axiom** | Backend logs | Cheap, queryable, generous free tier |
| **Clerk** | Admin auth (single user) | Magic-link in <10 minutes; we don't need full auth complexity |
| **Upstash Redis** | Rate limiting per IP | Free tier; serverless |

---

## 4. AI Architecture (LangGraph)

This is the part of the system the demo lives or dies on. The goal is for each
piece to map to a recognizable agent-engineering pattern an interviewer would
recognize and respect.

### 4.1 Public chat agent graph

```
                   ┌──────────────┐
                   │  user_input  │
                   └──────┬───────┘
                          │
                ┌─────────▼──────────┐
                │  input_guardrail   │  strip prompt injection,
                │                    │  PII pre-classification
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │   router (LLM)     │  classify intent:
                │                    │  Q_ABOUT_ME | FOLLOWUP |
                │                    │  OFF_TOPIC  | META
                └────┬───────────┬───┘
                     │           │
        ┌────────────┘           └──────────────┐
        │                                       │
┌───────▼────────┐                    ┌─────────▼──────────┐
│ retrieve_rag   │                    │ off_topic_handler  │
│ (subgraph)     │                    │ (polite refusal)   │
│                │                    └────────────────────┘
│  • semantic    │
│    search over │
│    events +    │
│    skills      │
│  • rerank      │
│  • dedupe      │
└───────┬────────┘
        │
┌───────▼─────────────────────────┐
│  agent_loop (tool-using LLM)    │  Claude Opus/Sonnet
│                                 │  Tools:
│  • Reads retrieved context      │  - show_artifact()
│  • Calls tools as needed        │  - get_skill_detail()
│  • Streams response             │  - request_followup()
│                                 │  - get_resume()
│                                 │  - web_search() [opt]
└───────┬─────────────────────────┘
        │
┌───────▼────────┐
│ output_guard   │  redact accidental PII leakage,
│                │  enforce no-fabrication policy
└───────┬────────┘
        │
        ▼
  stream to client
```

**State definition** (TypedDict):

```python
class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]  # convo history
    visitor_id: str                                        # anon session id
    intent: Literal["Q_ABOUT_ME", "FOLLOWUP", "OFF_TOPIC", "META"] | None
    retrieved_context: list[RetrievedChunk]               # RAG results
    tool_results: list[ToolResult]                         # for generative UI
    guardrail_flags: list[str]                             # PII, injection, etc.
```

**Checkpointer:** `PostgresSaver` from `langgraph.checkpoint.postgres`. Each
visitor gets a thread keyed by `visitor_id` (anonymous, browser cookie).
Conversation persists across reloads. We can also "time-travel" — useful for
demos ("let me show you what state the graph was in 3 messages ago").

### 4.2 Tools available to the public agent

Each tool is a single Python function decorated with `@tool`. The function
docstring is the tool description the LLM sees. New tools = drop a file in
`backend/tools/`, no other code changes. (This is the extensibility hook.)

| Tool | Purpose | Returns |
|---|---|---|
| `search_life_events(query, k=5)` | Semantic search over events | List[Event] with title, date, summary, asset refs |
| `get_skill_detail(skill_name)` | Structured profile of one skill | Skill object with evidence event IDs |
| `show_artifact(artifact_id)` | Surface a doc/image/repo link as generative UI | `{type, url, caption, render_hint}` |
| `request_followup(email, topic, urgency)` | Capture follow-up intent | Confirmation message + queued status |
| `get_resume(format="pdf"\|"markdown")` | Canonical resume | URL or markdown content |
| `get_timeline(year_from, year_to)` | List events in range for timeline UI | List[Event] |
| `web_search(query)` (Phase 2) | Tavily search for current AI/industry context | Search results |

### 4.3 Memory model

Two layers:

1. **Short-term (thread state):** the `messages` field in `ChatState`,
   persisted by the Postgres checkpointer. Replays automatically across
   reloads. Capped at last N turns to control token cost.

2. **Long-term (semantic):** the `life_events` + `skills` + `profile` tables
   with pgvector embeddings. Retrieved per-query, never persisted into the
   model's context window across turns. This is the canonical source of truth
   — the agent has no "memory" of facts beyond what RAG surfaces.

This separation is important: it prevents drift and hallucination, and means
updating the database (via admin chat) immediately changes what the agent
"knows" — no fine-tuning, no rebuild.

### 4.4 Admin intake agent (subgraph)

When Yizhu logs in to `/admin/chat`, a different graph runs:

```
   user says "Today I gave a talk at AI Engineer Summit"
              │
              ▼
   ┌──────────────────────┐
   │ structured_extract   │  Use Claude with `response_format=json`
   │                      │  to pull out: title, date, location,
   │                      │  significance (0-1), tags, summary
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ ask_for_assets       │  "Got any photos or slides to attach?"
   │  (interrupt node)    │  ── HUMAN IN THE LOOP ──
   │                      │  Admin uploads, returns asset IDs
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ compute_embeddings   │  Voyage embed of title + summary
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ propose_skill_update │  "This relates to your 'Public Speaking'
   │                      │   skill — should I bump it to level 4?"
   │  (interrupt node)    │  ── HUMAN IN THE LOOP ──
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │ commit_to_db         │  INSERT event + asset links + skill update
   └──────────────────────┘
```

The `interrupt` nodes are LangGraph's `interrupt()` primitive — the graph
pauses, returns control to the UI, waits for human input, then resumes from
exactly that state. This is itself a great demo: "here's how I do
human-in-the-loop with a stateful graph."

### 4.5 Follow-up timing agent (scheduled)

A separate FastAPI endpoint `/cron/evaluate_followups` runs every 6 hours
(triggered by Railway's cron, or by a Vercel cron hitting the endpoint).

For each `followup_request` with status=`pending`:

```
   ┌────────────────────────┐
   │ load_request_context   │  topic, captured_at, original chat history
   └───────────┬────────────┘
               │
               ▼
   ┌────────────────────────┐
   │ check_recent_events    │  Any life_events added since captured_at
   │                        │  semantically relevant to topic?
   └───────────┬────────────┘
               │
               ▼
   ┌────────────────────────┐
   │ check_industry_signal  │  Tavily search: anything happen in
   │  (optional)            │  the topic space recently?
   └───────────┬────────────┘
               │
               ▼
   ┌────────────────────────┐
   │ decide_send_now (LLM)  │  Claude evaluates:
   │                        │  - Time since request (not too soon, not stale)
   │                        │  - Relevance triggers present?
   │                        │  - Would Yizhu have a fresh angle?
   │                        │  Returns: send_now (bool), reasoning, draft
   └───────────┬────────────┘
               │
        ┌──────┴───────┐
        │ send_now?    │
        └──┬────────┬──┘
       no  │        │ yes
           ▼        ▼
       (defer)  ┌──────────────────────────┐
                │ draft_email              │  Personalized, references
                │                          │  what triggered the timing
                └──────────┬───────────────┘
                           │
                           ▼
                ┌──────────────────────────┐
                │ queue_for_admin_review   │  Status → awaiting_review
                │                          │  Admin dashboard shows draft
                └──────────────────────────┘
```

Note: the agent **never sends without human approval** in v1. The admin
dashboard surfaces drafts; Yizhu clicks Send. This is the safe default and
also lets the demo include "look at this email the agent drafted" stories.

In Phase 3, with confidence built up, we could allow auto-send for
high-confidence drafts.

### 4.6 LangGraph "power features" actively used (the showcase)

| Feature | Where used | Demo value |
|---|---|---|
| `StateGraph` w/ conditional edges | Public agent router | Standard agent pattern, recognizable |
| `PostgresSaver` checkpointer | All graphs | Conversation persistence, time travel |
| `interrupt()` | Admin intake, future approvals | Human-in-the-loop, the killer feature |
| Subgraphs | RAG retriever shared between public + admin | Composition, clean separation |
| Streaming (`astream` w/ mode=values, updates, messages) | All chat endpoints | Token streaming + intermediate state for "thinking" UI |
| Time-travel debugging | Admin dashboard "replay this conversation" | Demo: rewind and try a different path |
| `langgraph.prebuilt.ToolNode` | Public agent tool calls | Standard pattern, less custom code |
| `RemoteGraph` (future) | Calling from frontend without proxy | Future: cleaner deployment |

---

## 5. Data Model

### Tables (Postgres / Supabase)

```sql
-- Admin (single user, but model anyway for cleanliness)
create table admin_users (
  id uuid primary key default gen_random_uuid(),
  email text unique not null,
  created_at timestamptz default now()
);

-- Canonical profile (single row)
create table profile (
  id int primary key default 1 check (id = 1),
  full_name text not null,
  headline text,
  bio_short text,
  bio_long text,
  resume_pdf_url text,
  social_links jsonb,        -- {github, linkedin, x, ...}
  contact_policy text,        -- guidance for the agent on contact intros
  updated_at timestamptz default now()
);

-- Life events: the semantic memory
create table life_events (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text not null,
  event_date date,
  significance numeric(3,2),  -- 0.00-1.00
  tags text[] default '{}',
  embedding vector(1024),     -- voyage-3-large dim
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on life_events using ivfflat (embedding vector_cosine_ops);
create index on life_events using gin (tags);

-- Assets attached to events
create table event_assets (
  id uuid primary key default gen_random_uuid(),
  event_id uuid references life_events(id) on delete cascade,
  kind text check (kind in ('image','pdf','link','code')),
  storage_path text,           -- supabase storage path
  external_url text,
  caption text,
  ordering int default 0,
  created_at timestamptz default now()
);

-- Skills with evidence pointers
create table skills (
  id uuid primary key default gen_random_uuid(),
  name text unique not null,
  category text,               -- 'language','framework','domain',...
  level int check (level between 1 and 5),
  summary text,
  evidence_event_ids uuid[] default '{}',
  embedding vector(1024),
  updated_at timestamptz default now()
);
create index on skills using ivfflat (embedding vector_cosine_ops);

-- Chat sessions (visitor anonymity preserved)
create table chat_sessions (
  id uuid primary key default gen_random_uuid(),
  visitor_id text not null,    -- cookie id, anonymous
  mode text default 'public',  -- 'public' | 'admin'
  started_at timestamptz default now(),
  last_active_at timestamptz default now(),
  metadata jsonb               -- user-agent, country (rough), etc.
);

create table chat_messages (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references chat_sessions(id) on delete cascade,
  role text check (role in ('user','assistant','tool','system')),
  content text,
  tool_calls jsonb,
  tool_results jsonb,
  created_at timestamptz default now()
);

-- Follow-up requests
create table followup_requests (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references chat_sessions(id),
  email text not null,
  topic text not null,
  urgency text check (urgency in ('low','normal','high')),
  status text default 'pending'
    check (status in ('pending','awaiting_review','sent','dismissed')),
  captured_at timestamptz default now(),
  draft_subject text,
  draft_body text,
  draft_generated_at timestamptz,
  sent_at timestamptz,
  reasoning text               -- why the timing agent decided send now
);

-- Agent trace pointers (the rich state lives in LangSmith)
create table agent_traces (
  id uuid primary key default gen_random_uuid(),
  session_id uuid references chat_sessions(id),
  langsmith_run_id text,
  graph_name text,
  created_at timestamptz default now()
);
```

### Vector retrieval strategy

- Embed: `voyage-3-large` (1024 dim), with `input_type="document"` at index
  time, `input_type="query"` at query time.
- Index: `ivfflat` for now; switch to `hnsw` once row count > ~50K (won't
  happen for this use case).
- Hybrid search: vector + tag filter (e.g., `tags && ARRAY['agents']`).
- Rerank: optional Cohere rerank for top-20 → top-5 (cheap, big quality win).

---

## 6. Frontend

### Routes (Next.js App Router)

```
app/
  page.tsx                  -- public landing + chat
  admin/
    layout.tsx              -- auth wall (Clerk)
    chat/page.tsx           -- admin intake chat
    followups/page.tsx      -- review queue, send buttons
    events/page.tsx         -- timeline view + edit
    traces/page.tsx         -- LangSmith trace links
  api/
    chat/route.ts           -- proxies to Python /chat (SSE)
    admin/chat/route.ts     -- proxies to Python /admin/chat (auth-gated)
    upload/route.ts         -- signed upload to Supabase Storage
```

### Chat UX

Using Vercel AI SDK's `useChat` with a custom `fetch` that points at the
Next.js API route, which in turn proxies SSE from the Python backend. Standard
proxy pattern; lets us add auth checks in the Next layer.

Streaming surfaces:
- **Token stream** — assistant text appears character-by-character.
- **Tool call stream** — when the agent calls `search_life_events`, the UI
  shows a "🔍 Searching life events for 'agent projects'..." chip that
  resolves to a result count. This makes the agent's behavior visible.
- **Generative UI** — when the agent calls `show_artifact`, the UI renders
  the matching component inline (image carousel, PDF preview, repo card,
  timeline).

### Generative UI components

| Tool result `type` | Component |
|---|---|
| `image` | `<ImageCarousel images={...} />` |
| `pdf` | `<PDFPreview url={...} />` with download button |
| `repo` | `<RepoCard repo={...} />` (GitHub-style card) |
| `timeline` | `<Timeline events={...} />` (vertical, scrollable) |
| `skill_chart` | `<SkillRadar skills={...} />` |
| `resume` | `<ResumePreview /> + download` |
| `followup_confirm` | `<FollowupCard request={...} />` |

The agent doesn't know about React — it returns a `{type, payload}` shape;
the frontend dispatches on `type`. New component = one switch case.

---

## 7. Hosting & Deployment

| Layer | Host | Cost | Notes |
|---|---|---|---|
| Frontend | Vercel Hobby | $0 | Plenty for demo traffic |
| Backend (FastAPI + LangGraph) | Railway | ~$5–10/mo | Always-on container, supports cron |
| Postgres + pgvector + Storage | Supabase free tier | $0 | 500MB DB, 1GB storage — fine |
| LLM API (Claude) | Anthropic | ~$15–30/mo | Mostly Sonnet 4.6; Opus 4.7 for "deep" queries via routing |
| Embeddings | Voyage AI | <$1/mo | Index is small, queries are small |
| LangSmith | Free tier | $0 | 5K traces/mo |
| Resend | Free tier | $0 | 3K emails/mo, 100/day |
| Clerk | Free tier | $0 | <10K MAU |
| Upstash Redis | Free tier | $0 | 10K commands/day |
| Axiom | Free tier | $0 | 0.5GB ingest/mo |
| **Total** | | **~$25–40/mo** | Within $50 budget |

### Deployment flow

- `main` branch deploys both: Vercel auto-deploys frontend, Railway auto-deploys
  backend container.
- Database migrations: `supabase db push` from CI on backend deploy.
- Secrets: Vercel + Railway env vars. `.env.example` documents required keys.

### Environments

- `production`: branch `main`
- `preview`: every PR gets a Vercel preview + a temporary Railway service (or
  hits a shared staging Postgres) — useful for showing iteration in interviews

---

## 8. Observability & Evals

### Traces

- LangSmith captures every graph run (free tier: 5K/mo, plenty).
- Backend writes `langsmith_run_id` into `agent_traces` so the admin dashboard
  can deep-link to any conversation's trace.
- Live demo move: "let me show you the trace of this conversation" → click →
  full graph execution visualized.

### Logs

- Backend logs to Axiom via structured JSON (`structlog`).
- Frontend errors to Vercel's built-in error reporting.

### Evals

- `evals/` directory with YAML test cases. Each case:
  - `name`, `user_input`, `assertions` (e.g., `contains_tool_call: get_resume`,
    `does_not_hallucinate: true`, `cites_event_id: <uuid>`)
- Run via Promptfoo CLI in CI. Failing eval blocks merge.
- Also a "judge" eval: Claude scores answer quality against rubric (groundedness,
  relevance, tone).
- Eval suite is itself an interview talking point ("here's how I prevent
  regressions when I swap models").

### Admin dashboard widgets

- Active sessions today
- Follow-up requests by status
- Trace browser (last 50 conversations, filterable by intent)
- Cost ticker (LangSmith provides token counts → $ estimate)
- Eval status: last run, pass rate

---

## 9. Security & Privacy

### Public chat
- **Rate limit:** 20 messages / hour / IP (Upstash). Above that, polite block.
- **Prompt injection:** input scanner strips `[system]`, `ignore previous`,
  obvious injection markers. System prompt uses XML-tagged separation of
  trusted context vs. untrusted user input.
- **Hallucination control:** the agent's system prompt forbids stating facts
  about Yizhu not present in retrieved context. Low temperature (0.2).
  Output guard runs a quick groundedness check on factual claims.
- **PII in user input:** if visitor pastes their email/phone unprompted, the
  output guard scrubs it from logs but keeps it for the active turn.
- **Visitor anonymity:** cookie ID only, no IP stored long-term, no fingerprint.

### Admin
- Clerk magic-link auth. Single allowed email (`yizhu@tofuhq.com`).
- All `/admin/*` API routes verify the session server-side.
- Admin chat messages are not logged to LangSmith with full PII (use
  `metadata.skip_pii=true` flag).

### Email follow-up
- Email validation (regex + DNS MX check via lightweight lib).
- Double opt-in: first email sent is "you asked to be contacted — confirm by
  replying YES". Reduces abuse + spam complaints.
- Unsubscribe link on every email.
- Resend webhook updates `followup_requests.status` on bounce/complaint.

### Data
- Supabase Row-Level Security (RLS) on all tables; service role only for
  backend.
- Signed URLs for storage assets (1-hour TTL).
- Backups: Supabase daily snapshots (free tier).

---

## 10. Extensibility — Future-Proofing as AI Evolves

This section addresses the core requirement: "AI is changing fast — make it
easy to expand." The architecture has five seams where new capabilities slot
in without touching unrelated code.

### Seam 1: Model provider abstraction

LLM calls go through a single `llm.py` module that exposes `chat(model, ...)`,
`embed(model, ...)`, `judge(model, ...)`. Adding GPT-6 or Gemini 3 is a
provider registration, not a refactor. Per-route model selection lives in
config (`config/models.yaml`), so we can A/B test models without code changes.

### Seam 2: Tool registry

`backend/tools/__init__.py` auto-imports every file in `tools/`. Each tool
file defines one function with `@tool` decorator. Drop a file =
agent can use the tool on the next request. No registration boilerplate, no
graph rewrite.

### Seam 3: MCP server

We expose the entire `life_events`, `skills`, `profile` schema as an MCP
server (`backend/mcp_server.py`). Result: anyone with Claude Desktop, Cursor,
or another MCP client can connect and query Yizhu's profile. This is itself a
killer demo — "you can also chat with my data from your own AI tools."

### Seam 4: Plugin nodes for the StateGraph

The public agent graph supports `pre_agent` and `post_agent` hook nodes. New
capabilities like input rewriting, content moderation upgrades, or a new
reasoning step plug in here without restructuring the graph.

### Seam 5: Capability flags

Boolean flags in `config/capabilities.yaml`:
```yaml
voice_input: false
computer_use: false
multi_modal_images: true
web_search: true
self_critique: false
```
The agent reads these at graph compile time. Turning a capability on/off is a
config change + deploy.

### Forward-looking placeholders (not v1, but designed for)

- **Voice mode:** Vercel AI SDK supports `useChat` with audio; OpenAI Realtime
  or Anthropic equivalent slot in via Seam 1.
- **Vision input:** visitor uploads a screenshot — agent answers about it,
  cross-referenced against Yizhu's projects.
- **Computer use:** agent demonstrates Yizhu's work by navigating his GitHub
  live (probably gimmicky but interview-flashy).
- **Multi-agent debate:** two agents argue about which project best answers
  the visitor's question — surfaced as "thinking" UI.

---

## 11. Phased Rollout

### MVP (Phase 1) — target 2 weeks

**Goal:** something demoable end-to-end, even if rough.

- [ ] Supabase project + schema migration
- [ ] FastAPI + LangGraph skeleton, public agent graph with 2 tools
      (`search_life_events`, `get_resume`)
- [ ] Postgres checkpointer wired
- [ ] Next.js chat page with Vercel AI SDK, plain markdown rendering
- [ ] Seed `life_events` and `skills` manually via SQL (10–15 events,
      20 skills) — no admin chat yet
- [ ] Clerk auth on `/admin/*`
- [ ] Deploy to Vercel + Railway
- [ ] LangSmith integration

**Definition of done:** Yizhu's resume can link to a working URL where a
visitor can have a coherent, grounded conversation.

### Phase 2 — target +2 weeks

- [ ] Admin chat (intake agent w/ interrupts)
- [ ] File upload from admin chat
- [ ] Follow-up capture tool + admin review dashboard
- [ ] Generative UI components: timeline, image carousel, repo card
- [ ] Rate limiting
- [ ] Output guard + groundedness check
- [ ] First eval suite (10 cases)

### Phase 3 — target +2 weeks

- [ ] Follow-up timing agent (cron) — drafts only, manual send
- [ ] Resend integration end-to-end
- [ ] MCP server exposing profile
- [ ] Public observability page — "see how the agent thinks" (anonymized
      trace viewer)
- [ ] Polish: animations, mobile responsiveness, dark mode

### Stretch

- [ ] Voice input
- [ ] Vision (visitor uploads image)
- [ ] Self-critique loop on factual answers
- [ ] Per-visitor session summary email at end

---

## 12. Cost Estimate (Monthly)

Assumes ~500 chat sessions/month, ~6 turns each, ~3K tokens per turn average.

| Item | Tokens / month | Cost |
|---|---|---|
| Sonnet 4.6 chat (90% of queries) | ~7M in / ~3M out | ~$25 |
| Opus 4.7 chat (10%, deep queries) | ~800K in / ~300K out | ~$10 |
| Voyage embeddings | ~1M tokens | <$1 |
| Cohere rerank (optional) | ~500 calls | <$1 |
| Railway (backend) | — | $5 |
| Supabase | — | $0 |
| Vercel | — | $0 |
| LangSmith / Resend / Clerk / Upstash / Axiom | — | $0 (all free tier) |
| **Total** | | **~$40/mo** |

Within $50 budget. If traffic spikes, the cost-control levers are: route
more queries to Sonnet, shorten retrieved context, tighten rate limits.

---

## 13. Open Questions

1. **LangGraph hosting:** Railway (self-managed FastAPI) vs. LangGraph
   Platform Cloud. LangGraph Cloud is a great showcase ("I deployed on the
   official platform"), but free tier is limited. Decide after a load test.

2. **Visitor identity:** Pure cookie anonymity vs. optional sign-in (GitHub
   OAuth)? Sign-in unlocks per-user memory ("welcome back, last time we talked
   about X") — strong but adds friction. Lean: anonymous default, optional
   sign-in in Phase 3.

3. **Resume format:** PDF download only, or render markdown resume in-app and
   let the agent annotate sections as it talks? The latter is more impressive.
   Lean: in-app rendered + downloadable PDF.

4. **Voice:** Worth the demo wow factor? Adds significant cost + complexity.
   Defer to stretch.

5. **Public agent web search:** Useful for context ("what's the latest in
   agent frameworks?") but introduces hallucination risk and cost. Defer to
   Phase 3 with strict tool description ("only use for industry-current
   info, not facts about Yizhu").

6. **MCP discoverability:** Should the MCP server be public (anyone can
   connect) or token-gated? Public = better demo, but anyone can scrape.
   Lean: public, with same rate limits as chat.

7. **Domain:** `another-me.dev`? `yizhu.ai`? Decide before MVP launch.

8. **Self-host vs. managed Postgres:** Supabase free tier has cold starts.
   For demo reliability we might want Neon (also free, less cold start) —
   tradeoff is losing Supabase's bundled storage + auth.

---

## 14. Appendix: Tech Choice Rationale

### Why hybrid Python + TS instead of TS-only?
- **LangGraph (Python) is the most respected agent framework.** Building on it
  is itself a credentialing move for AI/agent eng roles.
- **Next.js + Vercel AI SDK is the best frontend stack for streaming AI UX.**
  No TS framework matches it on chat-specific DX yet.
- The hybrid is more code to maintain, but the work splits cleanly and the
  surface area is small (one HTTP boundary).

### Why Claude over GPT?
- Best-in-class reasoning and tool use as of model cutoff.
- Anthropic SDK has cleaner agent primitives.
- Demoing "another me" with Claude Opus 4.7 at the helm is a strong signal.
- (Practical: provider abstraction means we can swap if anything changes.)

### Why Supabase over Neon + S3 + Clerk + ...?
- One vendor, one bill, one set of docs. For a single-dev portfolio project,
  the consolidation is worth a small tax on per-component quality.
- Postgres + pgvector + storage + auth + RLS all in one is hard to beat for
  free.

### Why LangGraph over CrewAI / AutoGen / building from scratch?
- LangGraph's `StateGraph` is the cleanest abstraction for the conversation
  flow we need (routed, with HITL interrupts, with persistence).
- CrewAI is multi-agent-first; we don't need that for a single chat persona.
- Building from scratch is fun but a poor portfolio choice — interviewers
  want to see you use industry tools well, not reinvent them.

### Why Vercel AI SDK over LangChain.js?
- AI SDK is purpose-built for streaming chat UX; LangChain.js is broader and
  heavier.
- Vercel AI SDK pairs naturally with Next.js.
- We use Python LangGraph for the agent brain anyway — no need to also pull
  in JS agent framework.

---

## Next steps

1. Review this doc; lock in answers to Open Questions (or scope them out).
2. Pick a domain.
3. Scaffold the repo:
   - `backend/` — Python (uv), FastAPI, LangGraph
   - `frontend/` — Next.js 15
   - `infra/` — Supabase migrations, Railway config
4. Set up Supabase + Anthropic API key + LangSmith.
5. Start MVP checklist (Section 11).
