# AURA (SRU Assist) — Complete Project Breakdown for Mentor Review

---

## WHAT WE BUILT

**AURA (Autonomous University RAG Agent / SRU Assist)** — a citation-grounded AI chatbot that answers student questions about SR University's official handbooks and cohort regulations. It is embedded as a floating chat widget inside the university's student portal (SRAAP).

---

## THE PROBLEM WE SOLVED

Students have 4 official PDF handbooks (**660 total pages** across `Handbook 2026-27` 86 pp, `R23 Handbook` 238 pp, `R24 Handbook` 238 pp, and `R25 Handbook` 98 pp) covering rules, grading, attendance, hostel policies, exams, and contacts. Finding exact answers manually is painful and peer rumors frequently cause mistakes. We built an AI assistant that reads all 4 volumes and returns verified, page-cited answers inside the portal they already use.

---

## STEP-BY-STEP: WHAT WE DID FROM START TO END

### Step 1 — Data Collection & Extraction
- Collected 4 official PDFs in `data/`: `student_handbook.pdf` (86 pp, 2026-27), `R23_BTECH_20240322.pdf` (238 pp), `R24_BTECH_20240322.pdf` (238 pp), and `R25_BTECH_20260808.pdf` (98 pp)
- Built `scripts/extract_handbook.py` to convert PDFs → plain text with page markers (`===== PAGE N =====`)
- Pre-extracted `.txt` files stored in `data/` for fast loading (no repeated PDF parsing)

### Step 2 — Retrieval Engine (Hybrid BM25 + Semantic Reranking)
- Built `agent/retriever.py` (810 lines) — the core retrieval engine indexing **1,421 page-aligned chunks**
- **Chunking**: splits text into ≤1400 char chunks at paragraph boundaries; contact tables get special ≤400 char row grouping
- **Tokenization**: custom tokenizer with split + hyphenless forms, 4-rule stemmer, ~40 stopwords
- **BM25 scoring**: `k1=1.4`, `b=0.72` — per-document sub-indexes + compound index
- **Query expansion & student normalization**: `agent/normalize.py` (101 lines) maps student slang/typos to official terminology (e.g., `"att"`, `"condo"`, `"supply"`, `"reval"`, `"dabbulu"`)
- **Cohort & intent routing**: parses roll numbers (`agent/roll_decoder.py`) and regulation mentions (`R23`, `R24`, `R25`, `2026-27`) to search the applicable volume(s)
- **Two-stage reranking + embeddings**: adjacent-pair phrase promotion (`_phrase_rerank`) blended with optional Gemini embedding cosine similarity (`data/embeddings.json`)
- **No external vector DB, no torch, no langchain** — pure Python for portability

### Step 3 — LLM Integration & Failover
- Built `agent/llm.py` (149 lines) — OpenAI-compatible wrapper supporting **Google Gemini** (`GEMINI_API_KEY`, default `gemini-3.1-flash-lite`) and **OpenRouter** (`OPENROUTER_API_KEY`, default `nvidia/nemotron-3-ultra-550b-a55b:free`)
- Automated failover across `FALLBACK_MODELS` (`nvidia/nemotron-3.5-lightning:free`, `inclusionai/ling-3.2-flash:free`, `gemini-3.1-flash-lite`) to handle upstream quota or 503/429 spikes
- Automated `<think>` / reasoning trace stripping so students receive clean responses

### Step 4 — Agent Core, Directory Overlay & Post-Processing
- Built `agent/core.py` (1,279 lines) — full orchestration pipeline:
  - **Scope & prompt-injection guard** (`agent/scope_guard.py`, 54 lines): blocks off-topic/jailbreak probes at zero LLM cost
  - **Deterministic triage**: handles greetings, acknowledgements, roll-number profiling (`agent/roll_decoder.py`), verified FAQs, exact club counts (`agent/counts.py`), and live personnel lookups (`agent/contacts.py`) before invoking an LLM
  - **Clarify pre-pass** (`agent/clarify.py`, 149 lines): asks Boys/Girls hostel or programme/branch with one-tap chips when ambiguous
  - **Fast mode** (default): 1 LLM call with auto-retrieved chunks injected as context
  - **Agentic mode** (`AGENT_MODE=agent`): multi-step tool loop (up to 4 steps)
  - **Live hostel warden post-processing**: expands multi-turn context (`history[-4:]`), scrubs obsolete 2023 warden names (`Ms. Anitha GP`, `Dr. Rupesh Mishra`, `Dr. Anshu Kumar`), and ensures current In-Charge contact details (`Ms. S. Shobha Rani` / `Mr. A. Surender`) are included for Girls/Boys hostel queries
  - **Contextual CTAs** (`agent/cta.py`, 562 lines): generates click-to-email (`mailto:`) / click-to-call (`tel:`) action drafts for actionable grievances and certificates
  - **Grounded fallback + tool-call echo defense**: strips stray JSON/tool syntax and regenerates from retrieved chunks if needed

### Step 5 — Tools & Auxiliary Modules
- Built `agent/tools.py` (159 lines): `search_handbook(query)`, `calculator(expression)` (safe AST evaluator), optional `search_web(query)`
- Built `agent/contacts.py` (643 lines) + `data/contacts_override.json` for live campus directory overrides (overriding stale 2023 contacts)
- Built `agent/metrics.py` (142 lines) for latency percentile reporting

### Step 6 — Prompts
- Built `agent/prompts.py` (213 lines) — `SYSTEM_PROMPT`, `FAST_SYSTEM_PROMPT`, and `FALLBACK_PROMPT` with strict handbook grounding rules, multi-regulation awareness, honesty rule, and verified active campus personnel overrides

### Step 7 — SQLite Conversation Memory & Suggestion Bandit
- Built `agent/db.py` (261 lines) using stdlib `sqlite3` (WAL mode, `data/conversations.db`) keyed by `htno` and `session_id`
- Built `agent/stats.py` (194 lines) — recency-decayed topic-bandit ranker (`data/query_stats.json`) returning trending suggestion chips

### Step 8 — Flask API
- Built `app.py` (299 lines):
  - `POST /api/chat` — main endpoint (validates 1–1000 chars, IP rate-limit 25 req/min, roll detection, persistence, latency breakdown `retrieval_ms`, `llm_ms`, `latency_ms`)
  - `GET /api/history` & `DELETE /api/history` — retrieve/clear saved chat history by `htno` or `session_id`
  - `GET /api/suggestions` — trending topic chips
  - `GET /api/health` — status + active model check
  - `POST /api/sync` — push/fetch handbook updates or update live personnel records (`Bearer` token auth via `SYNC_TOKEN`)
  - `GET /` — serves `demo/index.html`

### Step 9 — Frontend Widget
- Built `static/widget.js` (885 lines) + `static/sru-logo.png` — **zero-dependency vanilla JS**
- Floating chat bubble → expandable 460px panel with brand gradient (`#23468A` → `#3E6BC0`)
- Widget footer branding: `Powered by` + SRU logo (`static/sru-logo.png`) + **Student Ambassador**, with scrolling guidance text naming **Dr. Sheshikala Martha** in bold
- In-flight request cancellation via interactive **Stop button** (`AbortController`), mini-markdown + LaTeX cleanup, citation chips, profile persistence (`localStorage`), one-tap clarify chips, suggestion chips, and CTA draft modals

### Step 10 — Demo Portal
- Built `demo/index.html` (218 lines) — mock SRAAP portal with:
  - University branding, navigation bar, and clean footer
  - **Demo Student** dashboard (`Roll No 23CSXXBXX`, B.Tech CSE AI & ML, Sem IV)
  - Live demo student switcher (`2303A51042`, `2101A04008`, `2404S72015`, reset) and one-click viva scenario buttons
  - Embedded widget via `<script src="/static/widget.js?v=2.3"></script>`

### Step 11 — Testing & Evaluation
- Built **60 automated unit & integration tests** across 7 files in `tests/` (`python -m pytest tests/ -q` → **60 passed**)
- Built `scripts/run_eval.py` against `tests/golden_set.json` (29 cases): **100% hit-rate @ top-6, MRR 0.79**
- Built `scripts/evaluate_benchmark.py` against `data/golden_eval_dataset.json` (33 cases, results in `data/golden_eval_results.json`): **96.04% semantic similarity**, **100% citation precision**, **100% factual accuracy**, **98.62% composite score**

### Step 12 — Deployment
- Deployed to **Render.com** (`render.yaml` blueprint: Python `3.13.7`, `gunicorn app:app --workers 2 --threads 4 --timeout 120 --bind 0.0.0.0:$PORT`)
- Live at: `https://sru-assist.onrender.com`

---

## TECHNOLOGY STACK

| Layer | What | Why |
|---|---|---|
| Backend | Python 3.12+, Flask | Lightweight server + REST API |
| LLM | Gemini / OpenRouter via `openai` client | Free-tier friendly with automatic failover |
| Search | Pure Python BM25 + optional Gemini embeddings | Zero external vector DB, portable, sub-ms retrieval |
| Persistence | Stdlib `sqlite3` (WAL mode) + JSON state | Zero extra DB install |
| PDF parsing | `pypdf` | Lightweight, no heavy ML deps |
| Frontend | Vanilla JS (`static/widget.js`) + `static/sru-logo.png` | Zero framework dependencies, embeddable |
| Deployment | Render.com | Auto-deploys from git |

**Total pip dependencies: 5** (`flask`, `openai`, `requests`, `pypdf`, `gunicorn`)

---

## HOW TO EXPLAIN TO YOUR MENTOR — SUGGESTED FLOW

1. **Problem (2 min):** Students struggle across 660 pages of 4 regulatory handbooks (`2026-27`, `R23`, `R24`, `R25`), while ungrounded LLMs fabricate rules without page citations.
2. **Live Demo (3 min):** Show the `demo/index.html` portal, switch student roll profiles (`2303A51042` vs `2404S72015`), ask *"What is the minimum pass marks?"*, trigger clarifying chips (*"what if i came to hostel at 12 o clock !"* → *Boys / Girls*), and demonstrate the CTA draft button.
3. **Architecture & Safety (5 min):** Walk through `check_out_of_scope` → `parse_roll_number` → `normalize` → `clarify` / `counts` / `contacts` → multi-doc BM25 + phrase reranking → LLM with fallback & hostel warden post-processing → citation extraction + CTA.
4. **Evaluation & Tests (2 min):** Highlight 33-case benchmark (`98.62%` composite, `100%` citation precision) and `60/60` passing pytest suite.
5. **Portal Integration (3 min):** 3-line widget embed + `POST /api/sync` for live handbook and personnel updates (`docs/PORTAL_INTEGRATION.md`).

---

## PROJECT STRUCTURE (for reference)

```
sru-chatbot/
├── agent/                  # Backend RAG agent & triage modules
│   ├── core.py             # Orchestration loop, triage, cache & post-processing (1,279 lines)
│   ├── retriever.py        # Multi-doc chunking, BM25 & optional dense rerank (810 lines)
│   ├── contacts.py         # Live personnel directory overlay & overrides (643 lines)
│   ├── cta.py              # Actionable mailto:/tel: CTA generator (562 lines)
│   ├── roll_decoder.py     # 10-digit enrollment number parser & cohort router (381 lines)
│   ├── counts.py           # Deterministic club/count resolver (360 lines)
│   ├── db.py               # Stdlib SQLite WAL history & profile persistence (261 lines)
│   ├── prompts.py          # System prompts + personnel overrides (213 lines)
│   ├── stats.py            # Recency-decayed suggestion ranker (194 lines)
│   ├── tools.py            # search_handbook + safe calculator + search_web (159 lines)
│   ├── clarify.py          # Deterministic ambiguity detector (149 lines)
│   ├── llm.py              # Gemini & OpenRouter client + failover chain (149 lines)
│   ├── metrics.py          # Percentile latency utilities (142 lines)
│   ├── normalize.py        # Campus slang & typo normalizer (101 lines)
│   ├── scope_guard.py      # Out-of-scope & prompt injection guard (54 lines)
│   └── config.py           # Zero-dep .env loader (15 lines)
├── app.py                  # Flask API routes, CORS & rate limiting (299 lines)
├── static/
│   ├── widget.js           # Embeddable vanilla JS widget (885 lines)
│   └── sru-logo.png        # Footer brand logo
├── demo/index.html         # Mock SRAAP portal ("Demo Student", v=2.3) (218 lines)
├── data/                   # 4 handbook PDFs + extracted .txt, embeddings.json, overrides & SQLite DB
├── scripts/                # Eval, extraction, directory sync & backup scripts
├── tests/                  # 7 pytest suites (60 tests) + 29-case golden_set.json
└── docs/                   # API.md & PORTAL_INTEGRATION.md
```
