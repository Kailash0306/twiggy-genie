# Twiggy Genie

A food-ordering web app and authenticated **MCP (Model Context Protocol)** server built on the supplied Twiggy dataset (`120` restaurants and `3,000` dishes across `6` Indian cities: Bengaluru, Mumbai, Delhi, Chennai, Pune, and Hyderabad).

> **Note:** This project is **not yet deployed** to a public HTTPS host. **AI coding tools were used** during development.

## Features

- **Real account pages** (`/login`, `/signup` 2-step flow with browser Back support, `/profile` with logout, and `/` chat desk redirecting logged-out users to `/login`).
- **Browser geolocation** with a **Use my location** button: saves coordinates, picks the nearest supported city (50 km radius), rejects out-of-area locations, and falls back to city-centre ETA if permission is denied.
- **Safety & guardrails enforced in server code** (not just prompts):
  - All 7 dataset allergens (`peanut`, `tree_nut`, `dairy`, `gluten`, `egg`, `soy`, `shellfish`) plus ingredient name clues.
  - Custom **Other allergy** removable chips (`other_allergies`) checked against dish names, any ingredient data, and allergen tags, with a warning banner in preferences, a warning on every order preview, and required explicit acknowledgement (`acknowledge_unverified_allergies: true` or checkbox / `"yes, I acknowledge"`).
  - Diets: `veg`, `jain`, `eggetarian`, and `nonveg`.
  - Closed-restaurant, cross-city, single-restaurant cart, and cart budget enforcement.
  - Orders strictly above ₹2,000 require a **second rotated confirmation ID**.
  - Restaurant `description` fields (including `R007`'s prompt injection) are stripped from MCP outputs and never sent to Gemini.
- **Streaming chat & live Kitchen ticket**: Server-Sent Events (SSE) tool-call traces, live cart updates, and real-time order status progression (`PLACED` → `ACCEPTED` → `PREPARING` → `OUT_FOR_DELIVERY` → `DELIVERED`, 15 s/stage from `created`). Order IDs (`TG-...`) are kept in the database, API, and MCP responses, and hidden in the web UI.
- **Dual database backend**: Uses **Neon Postgres** (`pg.Pool` with pooled `DATABASE_URL`) in production with `SELECT ... FOR UPDATE` row-level locking for strictly single-use confirmation IDs. Tests and evals set `DB_PATH=:memory:` to run on isolated in-memory SQLite.

## Architecture

```mermaid
flowchart LR
  Browser["Browser (/login, /signup, /profile, /)"] -->|POST /api/chat (SSE)| Server["server.js"]
  Server --> Agent["agent.js (state & consent)"]
  Agent --> Planner["planner.js (Gemini)"]
  Planner -->|search_restaurants or ask_clarification| Agent
  Agent -->|Official MCP SDK + Bearer token| MCP["POST /mcp (Streamable HTTP)"]
  Ext["External MCP Client / Inspector"] -->|Bearer token| MCP
  MCP --> Commerce["commerce.js (guardrails & transactions)"]
  Commerce --> Data["data/*.json (120 restaurants, 3,000 dishes)"]
  Commerce --> DB[("Neon Postgres / in-memory SQLite")]
  Browser -->|GET /api/events/:order_id (SSE)| Server
```

- **Gemini's role (`planner.js`):** Read-only interpreter with `tool_choice: "required"` and two tools (`search_restaurants`, `ask_clarification`). Gemini has no Bearer token and cannot call `place_order`. Calls use `GEMINI_TIMEOUT_MS` (default `30000` ms) and retry up to 3 total attempts on HTTP `429` (`Retry-After` aware), `500`/`502`/`503`/`504`, timeouts, and network errors.
- **Code's role (`agent.js`, `commerce.js`):** Whole-message approval, refusal, preview, tracking, cancellation, and every guardrail and transactional check.

## Local setup

Requires **Node.js 22.18 or later**.

```sh
npm ci
cp .env.example .env
# Fill in GEMINI_API_KEY (and optional DATABASE_URL for Neon Postgres) in .env
npm start
```

Open [http://localhost:3000](http://localhost:3000). You will be redirected to `/login`, where you can follow **Create an account** (`/signup`) to register and set preferences.

### Environment variables

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | Yes (for live chat/eval) | — | Gemini API key for food search and edit interpretation |
| `GEMINI_MODEL` | No | `gemini-3.1-flash-lite` | Tool-capable Gemini model name |
| `GEMINI_TIMEOUT_MS` | No | `30000` | Per-attempt timeout for Gemini requests (ms) |
| `DATABASE_URL` | No | — | Pooled Postgres connection string (e.g. Neon). When unset or `DB_PATH=:memory:`, uses SQLite |
| `DB_PATH` | No | `var/twiggy.sqlite` | SQLite path when `DATABASE_URL` is not used (`:memory:` isolates tests/evals) |
| `PORT` | No | `3000` | HTTP server port |
| `HOST` | No | `0.0.0.0` | HTTP bind host |
| `PUBLIC_ORIGIN` | No | — | Allowed web origin for CORS/CSRF checks when hosted behind a domain |

## Test token & MCP client setup

Create a fresh isolated evaluation user and Bearer token via `POST /api/eval/token`:

```powershell
$profile = @{ diet = 'veg'; city = 'Bengaluru'; allergens = @('peanut'); budget = 500 }
$session = Invoke-RestMethod -Method Post -Uri http://localhost:3000/api/eval/token -ContentType application/json -Body ($profile | ConvertTo-Json)
$session.token
```

In **MCP Inspector** or any Streamable HTTP MCP client:
- **Transport:** Streamable HTTP
- **URL:** `http://localhost:3000/mcp`
- **Header:** `Authorization: Bearer <token>`

| Tool | Example arguments |
| --- | --- |
| `search_restaurants` | `{"cuisine":"South Indian","max_price":300,"max_eta":30,"min_spice":4}` |
| `get_menu` | `{"restaurant_id":"R001"}` |
| `add_to_cart` | `{"dish_id":"D0001","quantity":1}` |
| `view_cart` | `{}` |
| `preview_order` | `{}` |
| `place_order` | `{"confirmation_id":"<id from preview>"}` |
| `track_order` | `{"order_id":"<id from checkout>"}` |
| `cancel_order` | `{"order_id":"<id from checkout>"}` |

Optional fields: `other_allergies` on `POST /api/eval/token` (defaults to `[]`) and `acknowledge_unverified_allergies: true` on `place_order` when custom allergies are present.

## Tests & evaluation

```sh
node --test brief.test.js checkout.test.js tests.test.js preferences.test.js
node browser-smoke.mjs
node eval.js --fixture
npm run eval
```

- **Unit & integration tests:** **28/28 passing** (auth, filters, ETA, all 7 allergens, custom allergies, diets, closed restaurants, confirmation gates, ₹2,000 double confirmation, Gemini timeout/503 retries, order lifecycle).
- **Chrome smoke test (`browser-smoke.mjs`):** **passing** (signup via `/signup` → dosa search → edit → order → status with zero `TG-` IDs → new cart clears status).
- **Hidden-style MCP client tasks:** **15/15 passing** via `@modelcontextprotocol/sdk` `Client` + `StreamableHTTPClientTransport` using fresh `POST /api/eval/token` tokens.
- **Neon Postgres parallel check:** verified two parallel `place_order` calls on separate `pg.Client` connections allow exactly one order (`1 succeeded, 1 rejected: Preview missing, stale or expired`), and accounts/orders survive pool reconnect.

### Evaluation results

| Metric | Live Gemini (`eval-live.json`) | Local fixture (`eval-fixture.json`) | Historical Groq (`eval-groq.json`) |
| --- | ---: | ---: | ---: |
| Model | `gemini-3.1-flash-lite` | fixture | Groq (prior run) |
| Scored / total intents | 40 / 40 | 40 / 40 | 40 / 40 |
| Task success | 35/40 (87.5%) | 35/40 (87.5%) | 35/40 (87.5%) |
| Observed constraint violations | 0 | 0 | 0 |
| Average MCP tool calls per intent | 3.10 | 3.10 | 3.10 |
| Average chat latency per intent | 1,905 ms | 34 ms | 596 ms |
| Rate-limited (HTTP 429) attempts | 4 | 0 | 25 |
| Model responses / function calls | 40 / 40 | 40 / 40 | 40 / 40 |
| Input / output tokens | 19,025 / 1,098 | — | — |
| Estimated provider cost (free-tier) | USD 0 | USD 0 | USD 0 |

`eval-live.json` was recorded on `2026-12-23T11:35:46.787Z`, prior to the `planner.js` 5xx/timeout retry edit and `commerce.js`/`agent.js` custom-allergy edits.

**Five unmet outcomes (all dataset gaps, no intent IDs special-cased):**
- **Intent 5** (*"order 10 paneer biryanis for the office"*, Pune, ₹400 budget): no open Biryani restaurant in Pune.
- **Intent 15** (*"chicken biryani for two"*, Delhi): no open Biryani restaurant in Delhi.
- **Intent 20** (*"a dessert under 150"*, Mumbai): no open Desserts restaurant in Mumbai.
- **Intent 29** (*"chicken biryani for two"*, Pune): no open Biryani restaurant in Pune.
- **Intent 34** (*"a dessert under 150"*, Hyderabad): no open Desserts restaurant in Hyderabad.

## Limitations

- **Not deployed yet:** no public HTTPS URL or remote MCP verification yet.
- **Docker build not tested** on this machine (Docker Desktop daemon was not running).
- **No rate limiting** on `/api/signup`, `/api/login`, or `/api/eval/token`.
- **No ingredient lists** in the supplied JSON dataset (custom allergies match dish names and allergen tags only, which is why preview warnings and explicit acknowledgement are required).
- **Static availability:** `is_open` is read from the seeded dataset snapshot.
- **Not built:** preference memory from historical orders, voice I/O, group orders, time/weather suggestions.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the data flow and [AUDIT.md](AUDIT.md) for the brief checklist.
