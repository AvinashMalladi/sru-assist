# AURA (SRU Assist) — Agentic Student Handbook Chatbot

**AURA** (*Autonomous University RAG Agent*, shipped as **SRU Assist**) is a citation-grounded
RAG chatbot built for the SR University student portal (SRAAP). Students ask questions in
natural language about credits, grading, CGPA, pass marks, attendance, condonation,
examinations, promotion rules, hostels, certificates, and campus contacts — and AURA answers
**strictly from official SR University handbooks and cohort regulations**, always with
**document + page citations**, actionable contact CTAs, and live personnel directory overrides.

This repository is a **self-contained production-ready project**: it ships the hybrid
retrieval engine, LLM failover client (Gemini + OpenRouter), deterministic triage layers,
Flask API with SQLite conversation persistence, an embeddable vanilla-JS widget with SRU
footer branding, a sanitized demo portal (`demo/index.html`), 60 automated tests,
evaluation harnesses, and Render deploy configuration.

```
 Student question + optional htno / session_id / profile (widget / API)
        │
        ▼
 ┌──────────────────────────────────────────────────────────────┐
 │  Flask  POST /api/chat  (IP rate-limit + SQLite persistence) │  (app.py)
 └──────────────────────────────────────────────────────────────┘
        │
        ├─ 0► DETERMINISTIC TRIAGE (zero LLM cost):
        │      • Scope & prompt-injection guard (agent/scope_guard.py)
        │      • 10-digit enrollment decoder → cohort R23/R24/R25 routing (agent/roll_decoder.py)
        │      • Student slang & regional typo normalizer (agent/normalize.py)
        │      • Live personnel directory lookup & club counter (agent/contacts.py, agent/counts.py)
        │      • Boys/Girls hostel & branch clarify pre-pass (agent/clarify.py)
        │
        ├─ 1► AUTO-RETRIEVE  1,421 chunks across 4 volumes / 660 pages  (agent/retriever.py)
        │      • Two-stage BM25 + exact query-phrase promotion + optional Gemini dense re-ranking
        │      • Cohort-routed sub-indexes (Handbook 2026-27, R23, R24, R25)
        │      • Multi-turn conversational reformulation (history[-4:])
        │
        ├─ 2► FAST MODE (default, 1 LLM call via Gemini / OpenRouter failover)
        │      AGENT MODE (AGENT_MODE=agent): tool loop up to AGENT_MAX_STEPS:
        │      • search_handbook(query), calculator(expr), optional search_web(query)
        │
        └─ 3► Post-processing + grounded answer + citations + contextual CTA
               • Scrub obsolete 2023 hostel contacts & enforce active warden info
               • Sorted citations, e.g. "(Handbook 2026-27 p. 34)" / "(R23 Handbook p. 57)"
```

---

## Table of contents

1. [What has been built (feature timeline)](#what-has-been-built)
2. [Quick start](#quick-start)
3. [Architecture & request flow](#architecture--request-flow)
4. [Model & rate limits (OpenRouter)](#model--rate-limits-openrouter)
5. [Retrieval engine (how answers are found)](#retrieval-engine)
6. [Agentic loop & tools](#agentic-loop--tools)
7. [Multi-document support (2026-27 + R23)](#multi-document-support)
8. [Personalization, clarifying questions & suggestions](#personalization--conversation-features)
9. [API contract](#api-contract)
10. [Embeddable widget](#embeddable-widget)
11. [Evaluation & quality](#evaluation--quality)
12. [Reducing latency](#reducing-latency)
13. [Deployment (live)](#deployment--live-url)
14. [Real portal integration notes (sraap.in)](#real-portal-integration)
15. [Configuration (.env)](#configuration)
16. [Project layout](#project-layout)
17. [Design decisions (why it was built this way)](#design-decisions)
18. [Known limitations & roadmap](#known-limitations--roadmap)
19. [Team workflow & rules](#team-workflow--rules)

---

## What has been built

Built by the SRU student project team (2026). Each bullet maps to a commit in `git log`:

| # | Milestone | What it delivered |
|---|---|---|
| 1 | **SRU Assist v1** | Working agentic handbook chatbot: Flask API (`POST /api/chat`, `GET /api/health`), page-based chunking + pure-Python BM25 retrieval over the 86-page Student Handbook, LLM tool-calling loop via OpenRouter, embeddable vanilla-JS widget + mock demo portal. |
| 2 | **Chat-friendly formatting** | LaTeX/math markup banned in prompts; the widget ships a **mini-markdown renderer** (paragraphs, dash bullets, numbered lists, tables, bold, inline code, subscripts) with LaTeX cleanup (`\frac`, `\times`, `\[...\]`…) as a second safety net. Fixes the "raw `\frac` in the chat bubble" failure class seen in testing. |
| 3 | **Personalization & clarify-then-answer** | No settings UI — the bot gathers the student's *programme / branch / year / semester / hostel* by asking clarifying questions in the chat, and the widget auto-remembers each answer (`localStorage`, no server session). When a rule depends on programme/year and it is unknown, the agent asks **exactly ONE** clarifying question instead of guessing. Topic-bandit suggestion chips (`agent/stats.py` → `data/query_stats.json`) surface recent asks as short labels. |
| 4 | **Branding & portal prep** | Widget + demo rebranded to the SRAAP/SRU palette (primary **#23468A**, accents #97B9E2 / #dbe7f7), matching the live portal's stylesheet. Real-portal integration notes written up (see below). |
| 5 | **Production readiness** | `gunicorn` startup, `$PORT`/`FLASK_PORT` support, `render.yaml` Blueprint for one-click Render deploy. Deployed live at **https://sru-assist.onrender.com**. |
| 6 | **Documented live deployment** | Deploy URL recorded; README deploy guide verified. |
| 7 | **Eval harness + contract** | `tests/golden_set.json`, `docs/API.md` (API contract), `ARCHITECTURE.md` (decision record), `PRODUCTIONIZATION.md` (path to university infra). CI-friendly exit code (fails under 80% hit-rate). |
| 8 | **Multi-document + intent routing** | Second regulation added — **R23 B.Tech Handbook** (238 pages) — with per-document indexes, intent-based routing (name a regulation → search only that doc; comparison → split; else default to current handbook), `(R23 Handbook p. N)` citations. Eval expanded to **27 golden cases @ 93% → 100% hit-rate**. |
| 9 | **100% retrieval hit-rate** | Two-stage retrieval: BM25 recall + **exact query-phrase promotion** and **compound-word normalization** — e.g. "non-credit" matches the PDF's "noncredit", across *any* hyphenated pair, not just known ones. Final baseline: **100% hit-rate @ top-6, MRR 0.76** across all 27 cases. |
| 10 | **Contact/wifi fixes + clean data** | Three coordinated fixes for the "is it even in the handbook?" failure class: **generic hyphen/compound tokenization** (any `word-word` emits both split + joined forms, so "Wi-Fi"↔"wifi"), **contact-directory chunking** (email+mobile paragraphs split into ≤400-char row groups so "Who do I contact for Wi-Fi?" hits the Wi-Fi row instead of a 1500-char contact dump), **query-side synonym expansion** ("not working"/"internet" widen to the handbook's exact wording), plus a **PDF text repair** that rejoins emails the PDF split across lines (`g.rajeshwarreddy@sru.edu.i\n` → `@sru.edu.in`). Golden set now **29 cases; baseline 100% hit-rate @ top-6, MRR 0.79**. |
| 11 | **Cohort coverage (R24 & R25) + Roll Decoder + Normalizer** | Added R24 (238 pp) and R25 (98 pp) handbooks alongside auto-discovery (`1,421` total chunks across `660` pages), 10-digit enrollment number decoder (`agent/roll_decoder.py`), 60+ term slang/regional normalizer (`agent/normalize.py`), deterministic club counter (`agent/counts.py`), and prompt-injection guard (`agent/scope_guard.py`). |
| 12 | **Live Contacts Overlay, CTAs, SQLite Persistence & Dual LLM** | Added live directory overrides (`agent/contacts.py`, `POST /api/sync`), actionable `mailto:`/`tel:` CTAs (`agent/cta.py`), stdlib SQLite WAL history (`GET/DELETE /api/history`, `agent/db.py`), dual Gemini + OpenRouter failover (`agent/llm.py`), and optional Gemini embedding re-ranking (`data/embeddings.json`). |
| 13 | **Multi-Turn Hostel Safety, UI Branding & 60-Test Suite** | Enforced user-turn hostel disambiguation and obsolete-warden scrubbing (`agent/core.py`), branded the widget footer with `/static/sru-logo.png` (`Powered by [logo] Student Ambassador` + bold **Dr. Sheshikala Martha**), sanitized `demo/index.html` to **Demo Student**, and verified **60/60 pytest** tests. |

**Current benchmarks:**
- **29-case retrieval golden set (`scripts/run_eval.py`):** `100% hit-rate @ top-6 · MRR 0.79`
- **33-case full AURA benchmark (`scripts/evaluate_benchmark.py` / `data/golden_eval_results.json`):** `96.04%` semantic similarity, `100%` citation precision, `100%` factual accuracy, **`98.62%` composite score** across **1,421 chunks** (`660` total pages).

---

## Quick start

```bash
cd sru-chatbot
pip install -r requirements.txt

# one-time: copy .env.example -> .env and add GEMINI_API_KEY and/or OPENROUTER_API_KEY
python app.py
```

Open **http://localhost:5000** → the mock student portal (**Demo Student**) loads → click the **💬** bubble
(bottom-right). The API runs on the same port.

`requirements.txt` is intentionally tiny (5 packages): `flask`, `openai`, `requests`,
`pypdf`, `gunicorn`. No numpy / torch / langchain / vector DB — by design.

---

## Architecture & request flow

```
 Flask  POST /api/chat ──►  agent/core.run_agent()
   │
   ├─0► clarify pre-pass (agent/clarify.py, ZERO LLM cost): ambiguous Boys/Girls
   │     hostel or programme/branch questions get a one-tap question first
   │
   ├─1► auto-retrieve: BM25 over handbook chunks (always; grounds the model)
   │     retriever.search() → _phrase_rerank → format_hits(top_k=4 in fast mode)
   │
   ├─2► LLM (OpenRouter, OpenAI-compatible client in agent/llm.py):
   │     fast  (default): exactly ONE call, tool-free prompt, grounded by context
   │     agent (opt-in):  tool loop up to AGENT_MAX_STEPS=4 rounds
   │              search_handbook(query)   more retrieval on demand
   │              calculator(expr)         safe CGPA / percentage arithmetic
   │              search_web(query)        Tavily fallback ONLY if handbook lacks it
   │
   └─3► answer + page citations (+ mode / tool_calls / latency_ms metadata)
```

**Module map** — each request flows through these pieces:

| Layer | File | Responsibility |
|---|---|---|
| HTTP | `app.py` | Routes (`/api/chat`, `/api/history`, `/api/health`, `/api/suggestions`, `/api/sync`), CORS, IP rate-limiting (25/min), validation (1–1000 chars), timing metrics |
| Agent | `agent/core.py` | `run_agent()` → scope guard, roll detection, directory lookup, clarify/count pre-passes, fast/agentic paths, hostel warden post-processing, CTAs, cache, grounded fallback |
| Scope Guard | `agent/scope_guard.py` | Rejects off-topic queries & prompt-injection/jailbreak probes at zero LLM cost |
| Roll Decoder | `agent/roll_decoder.py` | Parses 10-digit SRU enrollment numbers into cohort/regulation (`R23`, `R24`, `R25`) and degree metadata |
| Normalizer | `agent/normalize.py` | Rewrites 60+ campus slang/typographical/regional phrasing patterns to official handbook terminology |
| Directory | `agent/contacts.py` | Live personnel directory overlay (`data/contacts_override.json`) with predecessor tracking |
| Counter | `agent/counts.py` | Deterministic regex/table resolver for `"how many clubs"` queries |
| Clarify | `agent/clarify.py` | Deterministic, zero-LLM ambiguity check (Boys/Girls hostel, programme/branch) → `mode:"clarify"` + `options` chips |
| Retrieval | `agent/retriever.py` | Multi-doc PDF/URL/manifest ingestion, email-break repair, chunking incl. contact tables, BM25 indexes, doc routing, phrase rerank, optional Gemini dense similarity |
| CTA | `agent/cta.py` | Attaches actionable `mailto:` / `tel:` draft payloads when queries require contacting campus offices |
| Persistence | `agent/db.py` | Stdlib `sqlite3` (WAL mode) storage (`data/conversations.db`) for `htno` / `session_id` history |
| Tools | `agent/tools.py` | Tool JSON schemas + safe implementations (`search_handbook` / `calculator` / `search_web`) |
| Prompts | `agent/prompts.py` | `SYSTEM_PROMPT`, `FAST_SYSTEM_PROMPT`, `FALLBACK_PROMPT` with strict grounding & personnel overrides |
| LLM | `agent/llm.py` | OpenAI-compatible wrapper supporting **Gemini** primary (`GEMINI_API_KEY`) & **OpenRouter** failover (`OPENROUTER_API_KEY`), `<think>` stripping |
| Metrics | `agent/metrics.py` | Lightweight percentile calculations (`calculate_percentile`) |
| Config | `agent/config.py` | Tiny `.env` loader (no `python-dotenv` dependency) |
| Suggestion ranker | `agent/stats.py` | Recency-decayed topic bandit → `data/query_stats.json` → widget chips |

**Key guarantee — never crashes the widget:** if the provider rejects tool-calling or any
LLM call errors mid-loop, `core.py` degrades to a *grounded no-tool answer*
(`_grounded_answer`, mode `rag-fallback` / `rag-fallback-midloop`) instead of failing.
The HTTP layer returns HTTP 200 with `mode:"error"` and a safe message on any unexpected
exception. Full mode ladder in [Agentic loop & tools](#agentic-loop--tools).

---

## Model & rate limits (Gemini & OpenRouter)

`agent/llm.py` supports **Google Gemini** (`GEMINI_API_KEY` → defaults to `gemini-3.1-flash-lite`) as the primary low-latency provider when configured, and falls back seamlessly across **OpenRouter** (`OPENROUTER_API_KEY` → defaults to `nvidia/nemotron-3-ultra-550b-a55b:free` and `FALLBACK_MODELS`). Everything is configured via environment variables (`.env`), never hard-coded.

### Default models

| Provider | Model ID | Notes |
|---|---|---|
| **Gemini (primary if `GEMINI_API_KEY` set)** | `gemini-3.1-flash-lite` | Fast response speed, OpenAI-compatible Gemini endpoint (`generativelanguage.googleapis.com/v1beta/openai/`) |
| **OpenRouter (default fallback / free tier)** | `nvidia/nemotron-3-ultra-550b-a55b:free` (`OPENROUTER_API_KEY`) | Free ($0/token), strong reasoning, **tool-calling supported**, auto-failover across `FALLBACK_MODELS` (`nemotron-3.5-lightning:free`, `ling-3.2-flash:free`, `gemini-3.1-flash-lite`) |

### Free-tier rate limits (the RPM / RPD the README warns about)

OpenRouter's `docs/api/reference/limits` governs *all* `:free`-suffixed models with a
two-tier daily quota. Limits are **per account and shared across every key and every
`:free` model** — new keys or new accounts *(incorrectly)* do **not** raise them.

| Lifetime credits bought | Requests per minute (RPM) | Requests per day (RPD) |
|---|---|---|
| < **$10** | **20** | **50** |
| **≥ $10** (bought once, never expires) | **20** | **1,000** |

- **RPM is fixed at 20** for free variants — buying credits does **not** raise it.
  That is ~1 request every 3 s; bursts past it return **HTTP 429**.
- **RPD is the lever** — a one-time **$10 credit purchase bumps 50 → 1,000 requests/day
  permanently**, even later when your balance drops to zero. The classic free-tier unlock.
- **Practical budget:** at 50 RPD, a single class of ~100 students asking
  `AGENT_MODE=fast` (1 LLM call each) consumes the whole day twice. For any real portal
  launch, plan on the $10 top-up (→ 1,000/day) or a paid model + per-student rate limits.
- **429 handling:** treat it as "slow down" — add exponential backoff/retry (the widget
  shows a graceful "can't reach the server" message). Query your exact quota live with
  `GET https://openrouter.ai/api/v1/key` (returns `limit_remaining`, `limit_reset`).
- **Provider-layer limits also exist** (token-per-minute, peak-hour throttling), and
  free endpoints are served at **lower priority** than paid traffic.

### Current latency/uptime profile (OpenRouter model page, snapshot Sept 2026)

These numbers move constantly; treat them as order-of-magnitude.

| Metric | Value (snapshot) |
|---|---|
| Throughput (generation) | **~3 tokens/s** |
| Median latency (P50) | **~75 s** round-trip |
| Uptime (3-day) | **~98%** |
| 24h availability | ~77–78% (volatile; OpenRouter has raised 429/error rates recently) |

**Implication:** the default model is a huge, slow MoE. A 100-word answer alone costs
15–40 s of generation. This is the *single biggest latency factor* — see
[Reducing latency](#reducing-latency). The intended production step is swapping
`MODEL_NAME` for a fast model with credits (see `PRODUCTIONIZATION.md` for a provider
table).

### Data & privacy note

`:free` endpoints have no SLA and some providers **log prompts** for improvement
(NVIDIA's free endpoint states sessions are logged and may be used to improve their
products; logs are not linked to your identity). OpenRouter itself adds connection logs.
Rule of thumb for this project: **nothing personal or confidential goes to a free
endpoint** — student PII stays out of prompts (we only send the profile block — programme/
branch/year/semester/hostel — the student chose to share in chat; never names,
ID numbers or contact details).

---

## Retrieval engine

Files: `agent/retriever.py` (810 lines), built on text extracted by `pypdf` (lazy, on first
load per document). Pure-Python BM25 retrieval over the **1,421-chunk index** runs in
**~0.55 ms** in memory — deterministic and zero external vector-DB fees. When
`GEMINI_API_KEY` and `data/embeddings.json` are available, dense cosine similarity
re-ranking interleaves with BM25 + phrase promotion cleanly.

**Pipeline (per document in `data/`):**

1. **Extract** — `extract_pdf()` opens the PDF with `pypdf`, runs `_repair_email_breaks()`
   over each page's raw text (rejoins addresses split across lines, e.g. `@sru.edu.i\n` →
   `@sru.edu.in`), and writes `data/<slug>.txt` with `===== PAGE <n> =====` markers.
2. **Chunk** — `split_page()` joins paragraphs into chunks of ≤ `MAX_CHUNK_CHARS = 1400`
   chars, while **contact-directory paragraphs** (email + 10-digit mobile) are split into
   ≤ `CONTACT_TARGET_CHARS = 400` row groups. Total across all 4 volumes: **1,421 chunks**
   (`Handbook 2026-27` = 344, `R23 Handbook` = 346, `R24 Handbook` = 346, `R25 Handbook` = 385).
3. **Tokenize + stem** — `tokenize()` lowers the text, extracts `[a-z0-9]+(-[a-z0-9]+)*`
   units, and emits **both halves *and* the hyphenless whole** of every two-part compound
   (`Wi-Fi`→`wifi,wi,fi`, `re-evaluation`→`re,evaluation,reevaluation`,
   `non-credit`→`non,credit,noncredit`). This generalizes to *any* hyphen/compound pair,
   not a hardcoded list. A cheap suffix stripper collapses `pass↔passing`, `mark↔marks`,
   `es`/`s` plurals. ~40 common stopwords are dropped.
4. **Index** — a pure-Python **BM25** scorer per document (sub-indexes) plus one
   compound index. Parameters: **k1 = 1.4, b = 0.72**, standard IDF
   `log(1 + (N − n + 0.5)/(n + 0.5))`. Each sub-index gives the smaller regulation a fair
   share of results instead of being drowned by the bigger one.

**A single `retriever.search(query, top_k=6)` call does:**

- **Doc routing** (`_doc_hints`) — the query is scanned for a regulation id
  (`r23`, `R23`, `2023`, `2024`, `B.Tech 2023`…): one named regulation → search that
  document's sub-index only; several (a comparison) → round-robin slots evenly across
  them; none → default to the current handbook (the proven single-doc baseline). A query
  saying `old/previous/earlier/last year` routes to the older regulation.
- **Query expansion** (`expand_query`) — before tokenization, noted synonyms are appended
  *to the query string only* (the index is untouched, so baselines can't drift). Examples:
  `wifi → wifi wi-fi wireless network`, `internet → internet wifi broadband network`,
  `not working → not working issue problem down disconnected`,
  `contact → contact reach report help desk helpline number`. BM25 + phrase rerank still
  favor exact matches; expansion only widens recall.
- **Two-stage reranking** (`_phrase_rerank`) — BM25 supplies recall; a second pass scans
  the candidate pool (up to `max(top_k*6, 30)` per doc) for the query's *adjacent term
  pairs* as an exact phrase and promotes those chunks to the front (BM25 order preserved
  inside each group). Phrase matching uses a **squashed comparison string** so
  `non-credit` matches `noncredit` and `Wi-Fi` matches `wifi`. "Promote, don't replace"
  keeps recall safe — non-matches backfill instead of being discarded.
- **Merge** — labels are walked round-robin in doc order until `top_k` chunks are filled
  (deduped), then packaged with `format_hits()` into blocks headed
  `[<label> · page <n>]` plus a matching citation list.

**Why BM25 + optional dense re-ranking over an external vector DB?** Pure-Python BM25
over ~1,421 chunks is instantaneous (~0.55 ms), deterministic, requires zero GPU/database
hosting, and exposes one stable interface (`get_retriever().search(query, top_k)` and
`format_hits(query, top_k)`). `rebuild()` drops the cached index and is called by `/api/sync`.

---

## Agentic loop & tools

`agent/core.py` orchestrates, in **two modes** switcheable via `AGENT_MODE`:

### Fast mode (default, `AGENT_MODE=fast`)
- **Exactly ONE LLM call** per question — no tools are offered, and the tool-free
  `FAST_SYSTEM_PROMPT` (which names no tools) makes tool-call echoing far less likely.
- The **auto-retrieved context** (top-4 chunks, `AUTO_CONTEXT_TOP_K=4`) is appended to
  the user message as `[system note]`, so answers are grounded *by construction*.
- History is trimmed to the last **6** messages (`FAST_HISTORY`) to keep prompts small.
- Response `mode: "fast"`. If the call errors, `mode: "fast-fallback"` with a grounded
  direct answer.

### Agent mode (opt-in, `AGENT_MODE=agent`)
- Auto-RAG runs the same, then the model is offered tools and may loop up to
  `AGENT_MAX_STEPS=4` rounds; history keeps 10 messages (`MAX_HISTORY`).
- **Citation harvesting** — every `search_handbook` result is scanned with a regex and
  merged (with auto-context pages) into the final `citations` array returned to the UI.

### Tools

| Tool | Purpose | Notes |
|---|---|---|
| `search_handbook(query, top_k)` | Keyword retrieval on demand | Same engine as auto-RAG; result blocks carry doc+page headers |
| `calculator(expression)` | CGPA / percentage math | Safe AST evaluator — only numbers, `+ - * / ( ) . %`; no `eval()` |
| `search_web(query)` | Tavily web fallback | Only offered when `ENABLE_WEB_SEARCH=true`; prompt forbids using it before `search_handbook` |

### Mode ladder (what `mode` can report)

| `mode` | Meaning |
|---|---|
| `fast` | single LLM call, grounded by auto-context (default `AGENT_MODE=fast`) |
| `fast-fallback` | single-call path failed → grounded direct answer |
| `clarify` | deterministic clarify pre-pass (zero LLM cost): asked a one-tap disambiguating question first, `options` holds the chips |
| `agent` | model used tools in the loop (`AGENT_MODE=agent`) |
| `rag-fallback` | provider rejected tools → grounded direct answer |
| `rag-fallback-midloop` | errored mid-loop → grounded direct answer |
| `error` | unexpected exception → safe generic message (still HTTP 200) |

Responses that ask a clarifying question (mode `clarify`) also carry an `options`
array the widget renders as one-tap chips, e.g. `["Boys Hostel", "Girls Hostel"]`.

### Tool-call echo defence
Free models sometimes echo a tool-call payload (`{"query": "…", "topk": 5}`) as plain
text instead of answering. Four layers stop it: (1) fast mode uses a tool-free prompt,
(2) `_normalize_question` unwraps any pasted tool-call JSON into the real question,
(3) `_cleanup_answer`/`_looks_like_tool_call` strip stray JSON or regenerate, and
(4) `_grounded_answer` is the final net: it re-queries the last 6 chunks with an explicit
instruction and returns a helpful non-answer as the last resort.

---

## Multi-document support

Four regulatory volumes are indexed side by side (via `DOC_SOURCES` + automatic discovery
of `R24`/`R25` PDFs inside `data/`):

| Document | Pages | Chunks | Applies to |
|---|---|---|---|
| `data/student_handbook.pdf` → `"Handbook 2026-27"` | 86 | 344 | general institutional rules (2026–27) |
| `data/R23_BTECH_20240322.pdf` → `"R23 Handbook"` | 238 | 346 | 2023 admission cohort (`23…`) |
| `data/R24_BTECH_20240322.pdf` → `"R24 Handbook"` | 238 | 346 | 2024 admission cohort (`24…`) |
| `data/R25_BTECH_20260808.pdf` → `"R25 Handbook"` | 98 | 385 | 2025 admission cohort (`25…`) |

When a student provides a 10-digit roll number (`2303A51042`) or names a regulation,
`agent/roll_decoder.py` and `agent/retriever.py` route queries automatically to the
corresponding handbook and cite its exact label + page, e.g. `(R23 Handbook p. 57)`.

---

## Personalization & conversation features

- **Student profile, gathered in chat (no settings UI)** — `agent/core.py` builds a
  `STUDENT PROFILE: programme=…; branch=…` block appended to the system prompt, so
  answers target the student's actual programme. The widget auto-remembers the details
  (`captureProfile`): `localStorage`, sent with every request. The student never fills a
  form — answering the bot's clarifying question (chip tap or plain text like "B.Tech CSE,
  sem 3, girls hostel") is enough, and the bot won't ask for an already-known detail.
- **Clarify-then-answer** — if a rule depends on programme/year and it's unknown, the
  prompt instructs the model to ask **exactly one** clarifying question (never guess).
  The widget auto-detects such questions and offers one-tap answer chips
  (`maybeClarifyChips`: Boys/Girls hostel, B.Tech/BBA/BCA/B.Sc./M.Tech/Diploma,
  CSE/ECE/EEE/…, Sem 1–8, Year 1–4).
- **Topic-based suggestion chips** — every typed question is folded onto a fixed set
  of handbook topics ("Promotion rules", "Attendance criteria", "CGPA / grading", …).
  Scores use **recency + frequency decay** (a bandit-style ranker:
  `score = count × 2^(−age_days/7)`, half-life 7 d), so recent, repeated asks surface as
  short topic labels. `GET /api/suggestions?limit=3` (default 3) returns clean labels →
  rendered as tap-able chips under the input. Stateless, JSON-persisted
  (`data/query_stats.json`), swappable for a model-based recommender behind the same
  interface.
- **Deterministic clarify pre-pass (zero LLM cost)** — before any LLM call,
  `agent/clarify.py` checks whether the question is ambiguous on a dimension the
  handbook genuinely splits and asks **one question first**:
  - *Boys/Girls hostel* — any hostel/dining/mess/fee/room question asks
    "Boys or Girls hostel?" (rules, facilities and contacts differ per side)
    when the student hasn't already said, whether in the query, recent chat
    history, or the `profile.hostel` field the widget fills from a chat answer.
  - *Programme/branch* — when the retrieved chunks for the question actually mix
    ≥2 programmes (e.g. "How many total credits do I need to graduate?") and the
    profile/branch is unknown, it asks "Which programme or branch are you in?".
  - neither fires when a regulation (e.g. "in R23") is named — doc routing
    already disambiguates that axis — and both are suppressed once the student
    declared the value. The reply is `mode:"clarify"` with an `options` array
    the widget renders as one-tap chips. Same rule is echoed in the prompts for
    the LLM-generated path, so the model never mixes the two sides' details.
- **History** — the widget keeps the conversation in memory and sends messages with each
  request (stateless server, no user accounts); the server keeps the last 6 (fast) or 10
  (agent) rounds.
- **Honesty rule** — all prompts now state that content you did *not* retrieve is **not
  proof of absence**: the bot must never claim a policy "is not in the handbook". Instead
  it says it couldn't find it in the pages it has, suggests rephrasings/keywords (e.g.
  `wifi`, `Wi-Fi`, `internet`, `help desk`), and points to the Student Help Desk.

---

## API contract

Base URL: `http://localhost:5000` (dev) · `https://sru-assist.onrender.com` (live).

**`POST /api/chat`**
```json
{
  "message": "What is the minimum pass percentage?",
  "history": [ { "role": "user", "content": "…" }, { "role": "assistant", "content": "…" } ],
  "profile": { "programme": "B.Tech", "branch": "CSE (AI & ML)", "year": "2", "semester": "4" }
}
```
`message` required (1–1000 chars); `profile` keys each ≤40 chars. Response:
```json
{
  "answer": "…markdown text with (Handbook 2026-27 p. 34) citations…",
  "citations": ["Handbook 2026-27 p.34"],
  "tool_calls": [ { "tool": "search_handbook", "args": { "query": "pass marks", "top_k": 5 } } ],
  "mode": "fast",
  "latency_ms": 4123
}
```
`mode` is one of the [ladder](#mode-ladder-what-mode-can-report). `latency_ms` measures the
full server round-trip including the LLM call.

**`GET /api/history`** & **`DELETE /api/history`** — query `?htno=...` or `?session_id=...`
to retrieve or clear saved conversation turns persisted in `data/conversations.db` (SQLite WAL).

**`GET /api/suggestions`** → `{ "suggestions": ["Promotion rules", "…"] }`,
takes `?limit=` (default 3) → top topic labels by recency-decayed popularity.

**`GET /api/health`** → `{ "status": "ok", "model": "<id>" }`.

**`POST /api/sync`** — portal-push content ingestion & live personnel updates. Accepts
either a handbook JSON manifest (`{"label": …, "sections": […]}` / `{"url": …}`) to
update `data/documents.json` and rebuild the index, or `{ "type": "personnel_update",
"position_id": …, "name": …, "phone": … }` to update `data/contacts_override.json`.
Requires `Authorization: Bearer <token>` (or `X-Sync-Token`) when `SYNC_TOKEN` is set.

Errors: `400 {"error": "message is required"}` / `"message too long (max 1000 chars)"`,
`429` when exceeding `25 req/min` per IP. Out-of-scope / prompt-injection queries are
refused cleanly (`mode: "scope_restricted"`). Full contract in `docs/API.md`.

Any stack (PHP, Node, Java…) can integrate — it's stateless HTTP + JSON.

---

## Embeddable widget

`static/widget.js` — **dependency-free vanilla JS** (~885 lines). Drop two tags into any
page:

```html
<script>
  window.SRU_CHAT = {
    apiUrl: "https://sru-assist.onrender.com",  // optional; defaults to its own origin
    botName: "AURA",
    welcome: "Hi! I'm AURA 🤖 …",
  };
</script>
<script src="https://sru-assist.onrender.com/static/widget.js?v=2.3"></script>
```

Features:
- Floating 💬 bubble + panel (`460px`, SRU brand gradient `#23468A` → `#3E6BC0`)
- Mini-markdown renderer (tables, bold, italic, lists, LaTeX cleanup) with escape-first XSS safety
- Citation chips (`📖 Handbook 2026-27 p.34`), one-tap clarify chips, dynamic suggestion chips
- Student profile & conversation continuity stored in `localStorage` (`htno`, `session_id`)
- Interactive **Stop** button (`AbortController`) to cancel in-flight requests
- Actionable CTA modals & buttons (`mailto:` / `tel:`) for certificates and complaints
- Branded widget footer displaying `Powered by` + SRU logo (`/static/sru-logo.png`) + **Student Ambassador**, and scrolling guidance credit `Developed by students under the guidance of **Dr. Sheshikala Martha**`

The local mock portal (`demo/index.html`) runs with an anonymized **Demo Student** header, live cohort roll-number switcher buttons, and one-click demo scenarios.

---

## Evaluation & quality

1. **Automated test suite (`60` tests):**
   ```bash
   python -m pytest tests/ -q
   ```
   Covers API edge cases, SQLite persistence, roll decoding, CTA drafting, contacts directory overrides, performance percentiles, and multi-turn hostel warden loopholes (`60 passed`).

2. **Retrieval golden set (`29` questions in `tests/golden_set.json`):**
   ```bash
   python scripts/run_eval.py            # retrieval-only, fast, no API cost
   python scripts/run_eval.py --k 8      # widen retrieval window
   python scripts/run_eval.py --full     # runs live agent and checks citations
   ```
   Baseline: **100% hit-rate @ top-6 · MRR 0.79** (exit code fails under 80%).

3. **Full end-to-end benchmark (`33` cases in `data/golden_eval_dataset.json`):**
   ```bash
   python scripts/evaluate_benchmark.py
   ```
   Recorded results in `data/golden_eval_results.json`: **96.04% semantic similarity**, **100% citation precision**, **100% factual accuracy**, **98.62% composite quality score**.

---

## Reducing latency

Answers already arrive in a few seconds; to hit a consistent **2–3 s**, fix these in
order.

### 1. The model is the single biggest factor
The default `nvidia/nemotron-3-ultra-550b-a55b:free` is a huge MoE and **writes ~3 tok/s**
(OpenRouter snapshot: P50 latency ~75 s, ~98% uptime — and free-tier availability has
been volatile, ~77–78% over 24 h). At that speed a 100-word answer alone takes 15–40 s of
generation. **Nothing in code fixes that — swap `MODEL_NAME`:**

```env
MODEL_NAME=<a faster model id from https://openrouter.ai/models>
```

Prefer a small/fast model (e.g. an OpenAI/Azure/Gemini/Cerebras or small MoE id) **with
credits**, then verify answer quality holds:
`python scripts/run_eval.py --full`. Real numbers decide the model, not marketing.

### 2. Fewer LLM round-trips (done in code)
One question used to cause up to **5 LLM calls** (auto-RAG + up to 4 tool rounds). There
is now a **`fast` mode — the default**:

- `AGENT_MODE=fast` → **exactly one LLM call**, grounded by auto-retrieved context;
  cited pages still come from the auto-context. Response `mode:"fast"`.
- `AGENT_MODE=agent` → the original multi-step tool loop (`AGENT_MAX_STEPS` rounds,
  `mode:"agent"`), for models where tool-calling is reliable. Two knobs: max 4 rounds,
  `search_web` gated by `ENABLE_WEB_SEARCH`.

### 3. Smaller prompts (done in code)
- `AUTO_CONTEXT_TOP_K=4` (was 6) chunks in the prompt → less time-to-first-token.
- History trimmed to the last **6** messages in fast mode (10 in agent mode).
- `MAX_TOKENS=700` caps each generation → answers stop sooner.
- `LLM_TIMEOUT=90` — a stuck/slow provider call is treated as failed and falls back
  instead of hanging the bubble.

### 4. Deploy-level latency
- Render **free tier sleeps after ~15 min idle** → first request after idle takes ~40 s.
  Use a paid/persistent plan, a cron keep-alive ping, or university hosting to remove
  that spike.
- Optional: SSE streaming is on the roadmap (first token appears while the rest streams),
  already deploy-geared via gunicorn + nginx.

**Check what you're actually hitting:** responses now include `latency_ms` in the
`/api/chat` JSON — benchmark before/after each change.

Quick wins table:

| Change | Effect |
|---|---|
| `MODEL_NAME` → fast model | 5–10× on generation (the essential fix) |
| `AGENT_MODE=fast` (default) | up to 5 calls → 1 call per question |
| `AUTO_CONTEXT_TOP_K=4` | smaller prompt, faster TTFT |
| `MAX_TOKENS=700` | shorter session bound per answer |
| paid hosting / keep-alive | kills the ~40 s cold-start spike |

And remember the **rate-limit ceiling** (see [Model & rate limits](#model--rate-limits-openrouter)):
at 20 RPM and 50 RPD (before the $10 unlock) even a healthy demo can 429; plan quota
before hammering the free model in front of an audience.

---

## Deployment & live URL

**Live:** https://sru-assist.onrender.com (Render free tier, Blueprint `render.yaml`,
`gunicorn app:app --workers 2 --threads 4`).

1. Push to GitHub: `git remote add origin https://github.com/<you>/sru-assist.git && git push -u origin master`.
2. Render → Sign in with GitHub → **New + → Blueprint** → select the repo (reads `render.yaml`).
3. Fill secrets: `OPENROUTER_API_KEY`, `MODEL_NAME`, `TAVILY_API_KEY`.
4. Deploy → HTTPS URL → point any page's widget at it.

Free-tier notes: sleeps after ~15 min idle (first request ~40 s warm-up);
`data/query_stats.json` resets on redeploys (ephemeral disk); OpenRouter's 50 RPD free
quota is shared by every student using the deploy. `$PORT` is respected, so
it also runs on Railway/Fly.io unchanged.

---

## Real portal integration

The live portal **sraap.in** is server-rendered **PHP + Bootstrap 5 + jQuery**. The
widget is paste-in: the two tags in the next section, just before `</body>` (e.g. in
`student/dash_board.php` or a shared footer include). The brand palette was matched to
`assets/css/style.css` (primary **#23468A**, accents **#97B9E2 / #dbe7f7**). Public pages
disable right-click/devtools via inline JS — this does not affect the widget. In
production, restrict CORS in `app.py` (`add_cors`) to `https://sraap.in`.

**There are two halves to the integration** (full guide in `docs/PORTAL_INTEGRATION.md`):

**A · Widget embed** — put the bubble on portal pages:
```html
<script>
  window.SRU_CHAT = { apiUrl: "https://sru-assist.onrender.com", botName: "SRU Assist" };
</script>
<script src="https://sru-assist.onrender.com/static/widget.js"></script>
```

**B · Handbook from the portal, no PDFs in the backend** — two mechanisms:
- *Fetch (recommended)*: register a URL in `DOC_SOURCES`
  (e.g. `{"url": "https://sraap.in/api/handbook", "label": "Handbook 2026-27"}`). The
  portal serves a JSON manifest (`{ "sections": [{"page": 34, "text": "…"}] }`), a PDF,
  or plain text; the bot downloads + indexes it at startup.
- *Push*: the portal admin script calls `POST /api/sync`
  (`Authorization: Bearer <SYNC_TOKEN>`) with the same manifest; the backend writes the
  text, registers it in `data/documents.json`, and rebuilds the index immediately —
  no restart, no committed PDF. A PHP sample and curl examples are in the guide.

Production checklist (details in `PRODUCTIONIZATION.md`):
- [ ] Host behind HTTPS (gunicorn + nginx, or Render/Railway).
- [ ] Restrict CORS to the real portal domain.
- [ ] Add rate limiting / auth if exposed publicly.
- [ ] Swap the free model for a production-grade model in `.env` (and consider the
      one-time $10 top-up to lift the 50/day free-model cap → 1,000/day).
- [ ] Optional: log Q&A pairs to improve the FAQ.

---

## Configuration

| Env var | Required | Default | Meaning |
|---|---|---|---|
| `GEMINI_API_KEY` | yes (or OpenRouter) | — | Primary Google Gemini key (also enables optional semantic embedding re-rank) |
| `OPENROUTER_API_KEY` | yes (fallback) | — | OpenRouter key for fallback/open models (never commit) |
| `MODEL_NAME` | no | `gemini-3.1-flash-lite` (Gemini) / `nvidia/nemotron-3-ultra-550b-a55b:free` (OpenRouter) | Any OpenAI-compatible model ID |
| `AGENT_MODE` | no | `fast` | `fast` = 1 LLM call per question; `agent` = multi-step tool loop |
| `AGENT_MAX_STEPS` | no | `4` | Tool rounds when `AGENT_MODE=agent` |
| `AUTO_CONTEXT_TOP_K` | no | `4` | Handbook chunks injected into the prompt |
| `MAX_TOKENS` | no | `700` / `4096` | Answer generation cap |
| `LLM_TIMEOUT` | no | `8` (in code) / `.env` override | Seconds before an LLM call times out and fails over |
| `TAVILY_API_KEY` | no | — | Enables `search_web` fallback (agent mode) |
| `ENABLE_WEB_SEARCH` | no | `true` | `false` → handbook-only answers |
| `SYNC_TOKEN` | no | — | Requires `Bearer` / `X-Sync-Token` header on `POST /api/sync` |
| `DB_PATH` | no | `data/conversations.db` | Path to SQLite history database |
| `OPENROUTER_BASE_URL` | no | `https://openrouter.ai/api/v1` | Point at OpenAI/Azure/Ollama to switch providers |
| `PORT` / `FLASK_PORT` | no | `5000` | Bind port |

`.env` is auto-loaded by `agent/config.py` (no python-dotenv needed). See `.env.example`.

`/api/chat` responses include `latency_ms`, `retrieval_ms`, and `llm_ms` for benchmarking.

---

## Project layout

```
app.py                      Flask routes (/api/chat, /api/history, /api/suggestions, /api/health, /api/sync), CORS, rate limit
agent/
  core.py                   Orchestration: scope guard, roll decoder, contacts/counts triage, clarify, fast/agentic paths, hostel post-processing, CTAs
  retriever.py              Multi-doc PDF/URL/sync ingestion, chunking, BM25 + optional dense cosine re-rank
  contacts.py               Live directory overlay + data/contacts_override.json updates
  roll_decoder.py           10-digit SRU enrollment number decoder & R23/R24/R25 routing
  cta.py                    Contextual mailto:/tel: action generator
  counts.py                 Deterministic university/department club counter
  clarify.py                Deterministic clarify pre-pass (Boys/Girls hostel, branch)
  normalize.py              Campus slang, typo & Telugu-English query normalizer
  scope_guard.py            Off-topic & prompt-injection guard
  db.py                     Stdlib SQLite WAL history & profile store
  tools.py                  search_handbook, calculator, search_web
  prompts.py                System prompts, grounding & active directory overrides
  llm.py                    Gemini primary + OpenRouter failover client
  metrics.py                Percentile latency utilities
  config.py                 Zero-dependency .env loader
  stats.py                  Topic-bandit suggestion ranking → data/query_stats.json
static/
  widget.js                 Embeddable vanilla JS chat widget (Stop button, CTA modal, footer branding)
  sru-logo.png              Footer SRU logo asset
demo/index.html             Mock SRAAP portal ("Demo Student", widget v=2.3)
data/                       4 handbook PDFs + .txt, embeddings.json, contacts_override.json, query_stats.json, conversations.db
tests/                      7 pytest files (60 tests) + golden_set.json (29 cases)
scripts/                    run_eval.py, evaluate_benchmark.py, benchmark.py, extract_handbook.py, sync_directory.py, create_backup.py
docs/                       API.md & PORTAL_INTEGRATION.md
ARCHITECTURE.md             Design decision record
PRODUCTIONIZATION.md        University-infrastructure upgrade path
render.yaml                 Render Blueprint (deploy-ready)
requirements.txt            5 pip dependencies only
```

---

## Design decisions

(Full record in `ARCHITECTURE.md`.)

- **D1 · BM25 first, optional dense re-ranking without a vector DB** — instant (~0.55 ms over
  1,421 chunks), deterministic, zero heavy ML deps; blends with precomputed Gemini cosine
  similarity (`data/embeddings.json`) behind the same `search()` interface. Measured
  payoff: 100% hit-rate @6 on the 29-case retrieval golden set and 98.62% composite quality on the
  33-case benchmark.
- **D1b · Intent-based multi-document routing** — merging regulations blindly dropped
  accuracy to 81%; cohort/regulation routing (using `agent/roll_decoder.py` + `DOC_SOURCES`)
  keeps each batch's answers accurate.
- **D1c · Two-stage phrase promotion** — BM25 alone buries long table pages that hold the
  true answer; exact adjacent-pair promotion rescues them (preserving recall).
- **D2 · Always retrieve before generating (auto-RAG)** — answers are grounded by
  construction, not by hoping the model asks for context.
- **D3 · Dual-provider LLM failover & hard fallbacks** — supports Gemini + OpenRouter with
  automatic fallback across `FALLBACK_MODELS` and `_grounded_answer` recovery. Reliability
  over purity for students.
- **D4 · Clarify-then-personalize** — one clarifying question max; profile (plus 10-digit
  roll-number cohort) injected into the system prompt. Killed cross-cohort rule mix-ups.
- **D5 · Citations are a contract** — pages flow from chunk metadata, returned as JSON,
  so any UI renders source chips and evaluators verify grounding mechanically.
- **D6 · Stateless API + optional SQLite continuity** — history rides with each request
  and optionally persists to local SQLite WAL (`data/conversations.db`, `/api/history`)
  without requiring external DB servers.
- **D7 · Chat-safe formatting** — LaTeX banned in prompts + mini-markdown renderer with
  LaTeX cleanup as a second net.
- **D8 · Topic-bandit suggestion ranking** — typed questions are folded onto fixed
  handbook topics and scored by **recency × frequency decay** (`count × 2^(−age/7)`), so the
  chips reflect what students actually just asked, capped at 3. JSON-persisted,
  swappable for a model-based recommender behind the same `get_suggestions` interface.
- **D11 · Tool-call echo defence** — separate tool-free prompt in fast mode + JSON unwrap
  (`_normalize_question`) + cleanup/regenerate (`_cleanup_answer`, `_looks_like_tool_call`)
  + the `_grounded_answer` final net.
- **D12 · Contact-directory row chunking** — paragraphs carrying an email *and* a mobile
  number are split into ≤400-char row groups (`CONTACT_TARGET_CHARS`), so "Who do I
  contact for Wi-Fi?" hits the Wi-Fi row instead of a 1500-char dump of every contact.
- **D13 · Query-side synonym expansion** — high-value synonyms are appended to the query
  string only (`QUERY_EXPANSIONS`/`expand_query()`), never to the index, widening recall
  for questions that name things differently than the handbook ("internet not working" vs
  "Wi-Fi related issues") without drifting the golden-set baseline.
- **D14 · Repair PDF line-splits in text extraction** — `_repair_email_breaks()` rejoins
  addresses the PDF text layer broke across lines (`sru.edu.i\n` → `@sru.edu.in`), because
  a "the handbook has a typo" bug is really a PDF-extraction artifact.
- **D15 · Deterministic clarify pre-pass** — asking (Boys/Girls hostel, programme/branch)
  is decided in *code* before any LLM call (`agent/clarify.py`, zero token cost), not left
  to the model: the hostel facet uses a document-level fact (both hostels exist), the
  branch facet requires the retrieved chunks to actually mix ≥2 programmes, both respect
  query/history/profile and skip regulation-named questions. Fixes the "gave the other
  side's info" failure class without spending LLM quota.

---

## Known limitations & roadmap

- **Latency is model-bound** — the default free model writes ~3 tok/s (P50 ≈ 75 s);
  with `AGENT_MODE=fast` the same model still takes seconds. Full 2–3 s answers need a
  faster `MODEL_NAME` (see "Reducing latency"). Responses include `latency_ms` to measure it.
- **Free-tier constraints are real** — 20 RPM / 50 RPD (unless ≥$10 lifetime credits →
  1,000 RPD), lower server priority, provider logging on free endpoints, and volatile
  availability. Prototype-grade, not an SLA. The $10 unlock + a paid/fast model is the
  path to production.
- **Contact rows split at ~400 chars** — a single entry can straddle two adjacent chunks
  (name/room in one, phone/email in the next). The top-6 pool usually still contains both,
  but worst-case wording can land one half lower than ideal.
- **Wifi phrasing still has edge cases** — natural rephrasings of the Wi-Fi contact row
  (e.g. "Internet not working, where to report it?") retrieve it at rank ~7 in testing,
  outside the top-6 window. The synonym map covers the common phrasings; more expansion
  or embedding retrieval would close the rest.
- **Semantic paraphrase without Gemini key** — when `GEMINI_API_KEY` is unset, dense
  re-ranking (`_semantic_search`) disables safely and relies strictly on pure-Python
  BM25 + synonym expansion (`agent/normalize.py` + `QUERY_EXPANSIONS`).
- **PDF extraction quality** — complex tables can flatten during text pull; portal-pushed
  JSON manifests (`/api/sync`) preserve table structure and bypass PDF parsing.
- **No streaming** — answers arrive as one JSON message. Roadmap: SSE streaming
  (`stream=True` on the client), already deploy-geared via gunicorn + nginx.
- **Clarify turns add a round-trip (by design)** — Boys/Girls hostel and
  programme/branch questions that don't declare the dimension pause for exactly
  one clarifying question (`mode:"clarify"`, one-tap chips) before answering.
- **Ephemeral disk on Render free tier** — `data/conversations.db` and `data/query_stats.json`
  reset on redeploys unless backed by persistent disk or Postgres (see `PRODUCTIONIZATION.md`).

---

## Team workflow & rules

- Git repo per folder; use branches + PRs.
- AI coding tools: read `AGENTS.md` first (stack rules live there).
- **Never commit `.env`, real API keys, or student personal data.**
- Run `python -m pytest tests/ -q` (`60 passed`) and verify the live manual check:
  start `python app.py`, ask *"What is the minimum pass marks?"*, and verify the answer cites pages.
- Run `python scripts/run_eval.py` before any retrieval/prompt change; must stay ≥80%
  (currently 100% @29).