# Productionization Guide

For the team moving **AURA (SRU Assist)** from free-tier prototype hosting to university infrastructure.

## 1. Model & Provider Choice (no code edits needed)
The LLM layer (`agent/llm.py`) supports Google Gemini and OpenAI-compatible endpoints via env vars:

| Provider | Configuration | Model Notes |
|---|---|---|
| Google Gemini (primary if key set) | `GEMINI_API_KEY` | `gemini-3.1-flash-lite` default; low latency & high daily quota |
| OpenRouter (fallback / alt) | `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | `nvidia/nemotron-3-ultra-550b-a55b:free` + automatic `FALLBACK_MODELS` failover |
| OpenAI | `OPENROUTER_BASE_URL=https://api.openai.com/v1` | Paid, reliable tool-calling (`gpt-4o-mini`, etc.) |
| Azure OpenAI / Local (Ollama/vLLM) | Point `OPENROUTER_BASE_URL` to campus endpoint | Keeps prompts/data on campus |

After switching models or prompts, run both:
```bash
python -m pytest tests/ -q          # 60 automated unit & integration tests
python scripts/run_eval.py --full   # 29-case retrieval + answer eval
python scripts/evaluate_benchmark.py # 33-case benchmark (composite target >= 95%)
```

## 2. Hosting on university servers
- Install dependencies: `pip install -r requirements.txt` (5 packages: `flask`, `openai`, `requests`, `pypdf`, `gunicorn`)
- Serve behind WSGI:
  `gunicorn app:app --workers 2 --threads 4 --timeout 120 --bind 0.0.0.0:8000`
- Put nginx/Apache in front for TLS; proxy `/`, `/api/`, and `/static/` (including `/static/widget.js` and `/static/sru-logo.png`).
- Restrict CORS in `app.py` (`add_cors`) to the production portal origin (e.g. `https://sraap.in`).

## 3. Persistence (moving beyond local SQLite / JSON files)
- Currently conversations use stdlib SQLite WAL (`data/conversations.db` via `agent/db.py`), trending topics use `data/query_stats.json` (`agent/stats.py`), and personnel overrides use `data/contacts_override.json` (`agent/contacts.py`).
- For multi-instance horizontal scaling behind a load balancer, keep the `agent/db.py`, `agent/stats.py`, and `agent/contacts.py` interfaces and swap storage to Postgres + Redis.

## 4. Reliability & cost controls
- Built-in IP rate limiter in `app.py` caps `/api/chat` at `25 req/min` per IP (`429`); pair with nginx rate limiting.
- Pre-LLM deterministic layers (scope guard, roll decoder, contacts lookup, counts, clarify, cached FAQs) already avoid redundant API calls.

## 5. Security & Privacy checklist
- [ ] Keep `SYNC_TOKEN` configured and never expose it client-side (`/api/sync`).
- [ ] Keep prompt-injection filtering (`agent/scope_guard.py`) and strict grounding rules (`agent/prompts.py`).
- [ ] Maintain escape-first HTML rendering in `static/widget.js` (`esc()` before `inline()`).
- [ ] Never commit `.env`, real API keys, or student PII (`data/query_stats.json`, `data/conversations.db`).
- [ ] Rotate prototype API keys (`GEMINI_API_KEY`, `OPENROUTER_API_KEY`, `TAVILY_API_KEY`) prior to campus rollout.

## 6. Knowledge & personnel updates (semester ritual)
```bash
# 1. Drop new regulation PDFs into data/ (R24/R25/R26 auto-detected) or sync via POST /api/sync
python scripts/extract_handbook.py data/new_doc.pdf
# 2. Optionally refresh embeddings & verify quality gates
python -m pytest tests/ -q
python scripts/run_eval.py
```
Live staff/warden changes can also be pushed anytime via `POST /api/sync` (`type: "personnel_update"`) or `scripts/sync_directory.py`.

## 7. Backup hygiene
Run `python scripts/create_backup.py` before major releases to generate a clean timestamped zip (excluding `.env`, `.git`, caches, and venvs) in the parent folder while archiving older backups into `old backup/`.
