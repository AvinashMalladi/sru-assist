# Connecting AURA (SRU Assist) to the Portal (sraap.in)

Two integrations, both optional, both work together:

| Part | What it does | Where it lives |
|---|---|---|
| **A · Widget embed** | Puts the chat bubble into portal pages | Frontend (PHP templates) |
| **B · Content & directory sync** | The bot fetches handbooks or receives live content / personnel updates from the portal | Backend (`POST /api/sync`) + portal endpoint |

Part B keeps content decoupled for handover: the portal remains the single source of truth, and handbook or contact updates require zero backend code changes.

---

## Part A — Embed the widget in portal pages

The widget is a dependency-free vanilla JS bundle (`static/widget.js`) that loads `/static/sru-logo.png` from its own host for the footer attribution (`Powered by [SRU logo] Student Ambassador` and `Developed by students under the guidance of **Dr. Sheshikala Martha**`). On any portal page (PHP + Bootstrap 5 + jQuery in `sraap.in`), paste just before `</body>`:

```html
<script>
  window.SRU_CHAT = {
    apiUrl: "https://sru-assist.onrender.com", // deployed API host
    botName: "AURA",
  };
</script>
<script src="https://sru-assist.onrender.com/static/widget.js"></script>
```

Typical placement: a shared footer include, or `student/dash_board.php` so every student page has the bubble. See `demo/index.html` (`?v=2.3`) for the reference embed.

**Three integration facts you must know**
1. The API sends `Access-Control-Allow-Origin: *` in `app.py` (`add_cors`) for easy multi-origin testing; **in production restrict it** to `https://sraap.in` and ensure CORS allows `GET, POST, OPTIONS` (plus `DELETE` if portal clears history via `DELETE /api/history`).
2. Calls happen from the *student's browser* to the API host, so the API host must be reachable over HTTPS on the public internet.
3. The widget remembers the student's profile (roll number / regulation / programme / branch / year / semester / hostel) and `session_id` in `localStorage`, while `app.py` optionally stores conversation history in SQLite (`data/conversations.db`) for `GET /api/history`.

Config keys: `apiUrl` (defaults to the widget's script origin), `botName` (default `"AURA"`), `welcome`.

---

## Part B — Handbook & personnel updates from the portal

### B1 · Portal *serves* content → bot fetches

Expose a handbook endpoint in one of these formats:

| Portal endpoint format | Example | Notes |
|---|---|---|
| **JSON manifest** | `GET https://sraap.in/api/handbook` → `{ "sections": [{"page": 34, "text": "..."}] }` | Best — page numbers arrive intact, citations stay exact |
| PDF hosted on the portal | `GET https://sraap.in/api/handbook.pdf` | Downloaded and extracted identically to a local PDF |
| Plain text/markdown | `GET https://sraap.in/api/handbook.txt` | Split into pseudo-pages on ingest |

Register it in `DOC_SOURCES` (`agent/retriever.py`):

```python
DOC_SOURCES = [
    {"url": "https://sraap.in/api/handbook", "label": "Handbook 2026-27"},
    {"file": "R23_BTECH_20240322.pdf",       "label": "R23 Handbook"},
]
```

*(Note: additional regulation PDFs in `data/` such as `R24` and `R25` are also auto-discovered by `_auto_discover_data_pdfs()`.)*

### B2 · Portal *pushes* handbook content or personnel updates → `/api/sync`

```
POST https://sru-assist.onrender.com/api/sync
Authorization: Bearer <SYNC_TOKEN>        # required when SYNC_TOKEN is set in .env
Content-Type: application/json
```

**Push handbook JSON:**
```json
{
  "label": "Handbook 2026-27",
  "sections": [
    { "page": 34, "text": "..." },
    { "page": 35, "text": "..." }
  ]
}
```
Or `{ "label": "Handbook 2026-27", "url": "https://sraap.in/api/handbook" }` — writes the text, updates `data/documents.json`, and rebuilds the index live without restarting.

**Push live personnel/contact directory update:**
```json
{
  "type": "personnel_update",
  "position_id": "hostel_girls_manager",
  "name": "Ms. S. Shobha Rani",
  "phone": "9701578799",
  "office": "GH-1 Ground Floor Administration Desk",
  "notice": "Girls Hostel In-Charge"
}
```
Persisted immediately to `data/contacts_override.json` with audit timestamp and predecessor tracking.

#### PHP example (handbook sync)
```php
$payload = json_encode([
  "label" => "Handbook 2026-27",
  "sections" => $db->query("SELECT page_no, body FROM handbook_pages")->fetchAll(PDO::FETCH_ASSOC),
]);

$ch = curl_init("https://sru-assist.onrender.com/api/sync");
curl_setopt_array($ch, [
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_POST => true,
  CURLOPT_POSTFIELDS => $payload,
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/json",
    "Authorization: Bearer " . getenv("SRU_SYNC_TOKEN"),
  ],
]);
echo curl_exec($ch);
```

---

## Security checklist for production
- [ ] Set a strong `SYNC_TOKEN` and keep it server-side only.
- [ ] Restrict CORS in `app.py` (`add_cors`) to `https://sraap.in`.
- [ ] Validate portal manifests before pushing.
- [ ] Enforce HTTPS everywhere (widget host + sync endpoint).
- [ ] Keep `/api/chat` rate-limiting (`25/min` per IP built-in or nginx limit).
- [ ] Rotate prototype `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, and `TAVILY_API_KEY` values before launch.
