# Architecture & Decision Record

## What this system is
**AURA (Autonomous University RAG Agent / SRU Assist)** — an agentic RAG chatbot answering student questions strictly from the SR University Student Handbook and cohort regulations (`Handbook 2026-27`, `R23`, `R24`, `R25`), exposed via a Flask HTTP API and an embeddable vanilla-JS portal widget.

## Request flow
```
student question + optional htno / session_id / profile / history
      │
      ▼
Flask  POST /api/chat  (25/min IP limit + SQLite WAL logging)  ──►  agent/core.run_agent()
      │
      ├─0a► Scope & injection guard (agent/scope_guard.py)  ──► zero-LLM refusal
      ├─0b► Greeting / acknowledgement / verified FAQ / exact cache
      ├─0c► Enrollment number parser (agent/roll_decoder.py) ──► R23/R24/R25 routing + profile
      ├─0d► Live personnel directory lookup (agent/contacts.py) ──► verified staff/desk card
      ├─0e► Deterministic counters (agent/counts.py) & clarify pre-pass (agent/clarify.py)
      │
      ├─1► Auto-retrieve (hybrid BM25 + phrase rerank + optional Gemini embeddings)
      │      • 1,421 chunks across 4 documents (660 source pages), cohort-routed
      │      • student slang/typo normalization (agent/normalize.py) + multi-turn query carry
      │
      ├─2► LLM (agent/llm.py: Gemini primary / OpenRouter failover):
      │      fast  (default): single call grounded by top-K auto-context
      │      agent (opt-in):  tools loop up to AGENT_MAX_STEPS=4 rounds
      │        search_handbook(query), calculator(expr), search_web(query)
      │
      └─3► Post-processing & response assembly:
             • scrub obsolete 2023 hostel contacts; enforce active warden info on hostel turns
             • extract sorted page citations + contextual CTA buttons (agent/cta.py)
             • attach latency breakdown (retrieval_ms, llm_ms, latency_ms) & suggestions
```
If a provider fails or rejects tool-calling, `core.py` degrades to a grounded direct answer (`_grounded_answer`) rather than crashing the widget.

## Decisions and their reasons

### D1 · Pure-Python BM25 first, optional dense re-ranking without a vector DB
Pure-Python BM25 (`k1=1.4`, `b=0.72`) over the **1,421-chunk index** runs in sub-millisecond time (~0.55 ms retrieval) with zero heavy ML packages (`torch`/`langchain`/`faiss` not required). When `GEMINI_API_KEY` and `data/embeddings.json` are present, semantic cosine similarity re-ranking (`gemini-embedding-001`) interleaves with lexical hits cleanly; otherwise BM25 alone runs reliably.

### D1b · Cohort-aware multi-document routing
With four regulatory volumes loaded (`Handbook 2026-27` 86p, `R23` 238p, `R24` 238p, `R25` 98p), merging chunks blindly causes cross-batch collisions. `agent/roll_decoder.py` decodes 10-digit student enrollment IDs (e.g., `2303A51042` → batch 2023 / `R23`) and `agent/retriever.py` restricts retrieval to the matching handbook unless administrative services or comparisons span handbooks.

### D1c · Two-stage phrase promotion & contact-directory chunking
Long tables lose to short pages under length normalization; `_phrase_rerank` promotes chunks containing exact adjacent term pairs (comparing squashed forms so `non-credit` matches `noncredit` and `Wi-Fi` matches `wifi`). Contact directory paragraphs containing both email and 10-digit mobile numbers are split into ≤400-char row groups so individual service lookups rank first.

### D2 · Deterministic triage before LLM invocation
Greetings, acknowledgements, verified FAQs, club counts (`agent/counts.py`), clarify checks (`agent/clarify.py`), live contact directory lookups (`agent/contacts.py`), and scope refusals (`agent/scope_guard.py`) resolve in code before calling external models, cutting cost and latency while guaranteeing accuracy on exact counts and staff phone numbers.

### D3 · Live directory overlay & hostel warden post-processing
Static 2023 PDF pages still contain obsolete hostel contact numbers (`Ms. Anitha GP`, `Dr. Rupesh Mishra`, `Dr. Anshu Kumar`). Alongside `data/contacts_override.json` and system-prompt overrides, `agent/core.py` scans recent user turns (`_auto_context`, `_detect_hostel_side`, `_apply_live_directory_postprocess`) to scrub obsolete contacts deterministically and append verified active Girls (`Ms. S. Shobha Rani`, GH-1) or Boys (`Mr. A. Surender`, BH-2) In-Charge contacts whenever omitted in curfew/late-arrival/out-pass answers.

### D4 · Dual-provider LLM failover & tool-call echo defense
`agent/llm.py` supports Google Gemini (`gemini-3.1-flash-lite`) when `GEMINI_API_KEY` is present and OpenRouter (`nvidia/nemotron-3-ultra-550b-a55b:free` + `FALLBACK_MODELS`) with automatic failover on 429/503/empty choices, `<think>` stripping, tool-call JSON unwrapping/cleanup, and `_grounded_answer` recovery.

### D5 · Citations, CTAs, and SQLite conversation continuity
Citations flow deterministically from chunk metadata. `agent/cta.py` attaches actionable `mailto:`/`tel:` draft buttons when intent warrants it (preserving clarify context on short follow-ups). `agent/db.py` persists student conversations in local SQLite (`data/conversations.db`, WAL mode) keyed by `htno` and `session_id` without requiring external DB infrastructure.

### D6 · Embeddable zero-dependency UI widget
`static/widget.js` renders markdown safely (escape-first + LaTeX cleanup), remembers student profile in `localStorage`, supports mid-flight request abort (**Stop** button), displays trending topic & clarify chips, and brands its footer with `/static/sru-logo.png` (`Powered by` `<logo>` **Student Ambassador**) and **Dr. Sheshikala Martha** in bold.

## Layout
```
app.py                   Flask API routes, CORS, IP rate limiter
agent/core.py            Orchestration, triage, cache, hostel post-processing
agent/retriever.py       Multi-doc PDF/URL/sync ingestion, chunking, BM25 + embeddings
agent/contacts.py        Live campus contact directory overlay & override persistence
agent/roll_decoder.py    10-digit SRU enrollment number decoder & cohort router
agent/cta.py             Actionable mailto:/tel: CTA payload generator
agent/counts.py          Deterministic club/course counters
agent/clarify.py         Deterministic Boys/Girls hostel & branch clarify pass
agent/normalize.py       60+ term student slang, typo & regional normalizer
agent/scope_guard.py     Off-topic & prompt injection filter
agent/db.py              Stdlib SQLite WAL history & student profile store
agent/llm.py             Gemini + OpenRouter client & fallback chain
agent/prompts.py         Grounding, citation, honesty & override prompts
agent/stats.py           Recency-decayed trending topic chips
agent/tools.py           search_handbook, calculator, optional search_web
agent/metrics.py         Percentile latency calculation helpers
agent/config.py          Zero-dependency .env loader
static/widget.js         Embeddable vanilla JS chat UI
static/sru-logo.png      Footer SRU logo asset
demo/index.html          Mock SRAAP portal ("Demo Student")
tests/                   7 pytest suites (60 tests) + golden_set.json (29 cases)
scripts/                 Eval runners, PDF extraction, directory sync & backup tool
```

## Known limits
- Render free-tier instances sleep after ~15 min idle (cold-start latency spike).
- `data/conversations.db` and `data/query_stats.json` are local files on Render's ephemeral disk unless backed by persistent disk/Postgres.
- No SSE response streaming yet; `/api/chat` returns a single JSON response.
