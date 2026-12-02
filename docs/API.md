# AURA (SRU Assist) — API Contract (v1)

Base URL: `http://localhost:5000` (dev) · `https://sru-assist.onrender.com` (deployed)

The API supports stateless per-request history **and** optional SQLite conversation continuity (`htno` / `session_id`). Any stack (PHP, Node, Java…) can integrate over standard HTTP + JSON.

---

## POST /api/chat

Ask a question. Returns a grounded answer with handbook citations, optional clarification options, and optional action CTAs. Rate-limited to `25` requests/minute per IP (`429` with `mode: "rate_limited"`).

### Request
```json
{
  "message": "What is the minimum pass percentage?",
  "history": [
    { "role": "user", "content": "previous question" },
    { "role": "assistant", "content": "previous answer" }
  ],
  "profile": {
    "programme": "B.Tech",
    "branch": "CSE (AI & ML)",
    "year": "2",
    "semester": "4"
  },
  "htno": "2303A51042",
  "session_id": "optional-client-uuid"
}
```

| Field | Type | Rules |
|---|---|---|
| `message` | string | required, 1–1000 chars |
| `history` | array | optional, last 10 messages sent; server keeps last 6 (fast mode) / 10 (agent mode); roles `user`/`assistant` |
| `profile` | object | optional; keys `programme`, `branch`, `year`, `semester`, `hostel`, `roll_number`, `regulation`; auto-filled from roll numbers or clarifying answers |
| `htno` | string | optional 10-digit enrollment number (`2303A51042`); auto-decoded to cohort/regulation (`R23`, `R24`, `R25`) |
| `session_id` | string | optional client session identifier (server generates a UUID if omitted) |

### Response `200`
```json
{
  "answer": "…markdown text with (Handbook 2026-27 p. 34) citations…",
  "citations": ["Handbook 2026-27 p.34"],
  "tool_calls": [
    { "tool": "search_handbook", "args": { "query": "pass marks", "top_k": 5 } }
  ],
  "mode": "fast",
  "latency_ms": 4123,
  "retrieval_ms": 0.55,
  "llm_ms": 4120.0,
  "session_id": "…",
  "htno": "2303A51042",
  "suggestions": ["Promotion rules", "Attendance criteria", "CGPA / grading", "Exam schedules"]
}
```

| Field | Meaning |
|---|---|
| `answer` | Chat-safe markdown (`- ` bullets, pipe tables, `**bold**`). No raw LaTeX. |
| `citations` | Sorted `"<doc> p.<page>"` strings grounding the answer |
| `tool_calls` | Tools invoked in `agent` mode (empty array in `fast` / deterministic modes) |
| `mode` | One of: `fast` · `fast-fallback` · `cached` · `clarify` · `count` · `live_directory_match` · `verified_faq` · `profile_identified` · `invalid_roll_number` · `scope_restricted` · `greeting` · `acknowledgement` · `agent` · `rag-fallback` · `rag-fallback-midloop` · `rate_limited` · `error` |
| `options` | Present when `mode: "clarify"` or `"count"` — one-tap chips rendered by the widget (e.g. `["Boys Hostel", "Girls Hostel"]`) |
| `cta` | Optional action payload when query indicates an administrative request or grievance (email/call buttons) |
| `profile` | Returned when updated from a roll number detected in chat |
| `latency_ms` / `retrieval_ms` / `llm_ms` | Timing breakdown in milliseconds |
| `suggestions` | Top 4 trending topic labels based on popularity & student profile |

Behavior notes:
- Off-topic / prompt-injection queries are rejected cleanly at zero LLM cost (`mode: "scope_restricted"`).
- Ambiguous hostel side or programme/branch queries return `mode: "clarify"` with one-tap `options` chips at zero LLM cost; multi-turn hostel follow-ups apply live warden directory verification (`Ms. S. Shobha Rani` / `Mr. A. Surender`) and scrub obsolete 2023 names.
- Server errors return HTTP `200` with `mode: "error"` and a safe Help Desk fallback message.

### Errors
| Status | Body |
|---|---|
| 400 | `{"error": "message is required"}` or `{"error": "message too long (max 1000 chars)"}` |
| 429 | `{"mode": "rate_limited", "answer": "You are sending messages too quickly..."}` |

---

## GET /api/history & DELETE /api/history
- `GET /api/history?htno=2303A51042` or `?session_id=...&limit=50` returns `{ "htno", "session_id", "profile", "messages", "suggestions" }` from `data/conversations.db` (returns `400` if both `htno` and `session_id` are omitted).
- `DELETE /api/history?htno=...` or `?session_id=...` clears saved conversation turns (`{ "status": "cleared", "deleted_count": ... }`).

---

## GET /api/suggestions
```json
{ "suggestions": ["Promotion rules", "Attendance criteria", "CGPA / grading"] }
```
Returns up to `limit` topic labels ranked by **recency-decayed popularity** (`?limit=`, default `3`; accepts `?htno=` for profile-aware suggestions). Persisted in `data/query_stats.json`.

---

## GET /api/health
```json
{ "status": "ok", "model": "<model id>" }
```

---

## POST /api/sync
Portal-push sync endpoint (guarded by `Authorization: Bearer <SYNC_TOKEN>` or `X-Sync-Token` when `SYNC_TOKEN` is set in `.env`):
- **Document update:** `{ "label": "Handbook 2026-27", "sections": [{"page": 34, "text": "..."}] }` or `{ "label": "...", "url": "https://..." }` → updates `data/documents.json` and rebuilds the retriever index live.
- **Personnel directory update:** `{ "type": "personnel_update", "position_id": "hostel_boys_manager", "name": "...", "phone": "...", "email": "...", "office": "...", "notice": "..." }` → updates `data/contacts_override.json` with predecessor tracking.

---

## Widget embed (any portal page)
```html
<script>window.SRU_CHAT = { apiUrl: "https://sru-assist.onrender.com" };</script>
<script src="https://sru-assist.onrender.com/static/widget.js"></script>
```
Config keys: `apiUrl`, `botName` (defaults to `"AURA"`), `welcome`. The widget renders markdown, shows citation chips, persists profile & session in `localStorage`, supports **Stop** (`AbortController`) mid-request cancellation, renders action CTAs, and displays the branded footer (`Powered by` `<img src="/static/sru-logo.png">` `Student Ambassador` alongside `Developed by students under the guidance of **Dr. Sheshikala Martha**`).
