# Scoutlio API v1

JSON API of [Scoutlio](https://scoutlio.com), the website change monitor. It powers the browser extension and the Zapier, Make, n8n, Pipedream and Activepieces integrations. AI assistants use the MCP server instead (see the [README](README.md)). Base URL `https://scoutlio.com/api/v1`.

- Every call needs `Authorization: Bearer <token>`.
- Use a **personal API key** that the user creates on the Account page (at most 10, each shown once). API keys are for n8n, Pipedream, Activepieces and your own scripts: https://scoutlio.com/en/account#keys
- Request bodies are JSON (`Content-Type: application/json`, at most 50 kB). Times are ISO 8601 (UTC).
- Errors: HTTP status plus `{ "error": { "code": "…", "message": "…" } }`. `message` is in the account's language and can be shown to the user as is. `401 unauthorized` means the token is gone (signed out, revoked on the website, account deleted): ask the user for a new key.

| Code | Status | Meaning |
| --- | --- | --- |
| `unauthorized` | 401 | missing, wrong or revoked token |
| `invalid_request` | 400 | missing or malformed fields |
| `invalid_monitor` | 422 | monitor fields rejected (bad URL, interval not on the plan, …) |
| `plan_limit` | 403 | the plan's monitor limit is reached |
| `rate_limited` | 429 | too many manual checks, try later |
| `not_found` | 404 | no such endpoint, monitor or change (or it belongs to someone else) |

## Account

`GET /me` →

```json
{ "id": 1, "email": "a@example.com", "verified": true, "lang": "cs", "timezone": "Europe/Prague",
  "plan": { "id": "starter", "name": "Mini", "renews_at": "…", "cancel_at": null },
  "limits": { "max_monitors": 10, "intervals": [60, 360, 720, 1440], "js_monitors": 1, "price_tracking": true, "channels": ["email", "push", "telegram", "slack", "webhook"] },
  "monitors_count": 2,
  "web": { "dashboard": "https://scoutlio.com/cs/dashboard", "account": "https://scoutlio.com/cs/account" } }
```


## Monitors

Monitor object:

```json
{ "id": 5, "name": "Alza – iPhone", "url": "https://…", "selector": null, "interval": 60, "check_hour": null,
  "mode": "text", "price_alert": "any", "price_threshold": null, "js_render": false, "check_via": "server",
  "active": true, "status": "ok", "error": null, "price": { "amount": 1299, "currency": "CZK", "text": "1 299 Kč" },
  "last_checked_at": "…", "last_changed_at": "…", "next_check_at": "…", "created_at": "…",
  "web_url": "https://scoutlio.com/cs/monitors/5" }
```

`status` is `pending`, `ok` or `error` (`error` then holds the localized reason). `price` is set for `mode: "price"` once a price was found. `check_via` is `server` or `browser` (checked by the Chrome extension).

- `GET /monitors` → `{ "monitors": [ … ], "limits": { … } }` (newest first)
- `POST /monitors` `{ "url", "name"?, "interval" (minutes: 5, 10, 15, 30, 60, 360, 720, 1440), "selector"?, "check_hour"?, "mode"?, "price_alert"?, "price_threshold"?, "js_render"?, "check_via"? }` → `201 { "monitor", "check": { "status", "error" } }`. The first check runs right away, so the call can take up to ~20 s.
- `GET /monitors/:id` → `{ "monitor" }`
- `PATCH /monitors/:id` with any of the fields above plus `active` (true/false) → `{ "monitor" }`. Changing `url`, `selector`, `mode` or `js_render` starts a fresh history.
- `DELETE /monitors/:id` → `{ "ok": true }`
- `POST /monitors/:id/check` → `{ "check": { "status", "changed", "error" }, "monitor" }` (at most 10 manual checks per 10 minutes)

## Changes

A change is a snapshot that differs from the one before it.

- `GET /changes?before=<id>&limit=<1–100, default 30>` → `{ "changes": [ { "id", "monitor": { "id", "name", "url", "mode" }, "at" } ], "next_before": <id or null> }`, newest first. Pass `next_before` as `before` for the next page.
  - `&details=1` adds to each change `summary` (AI one-liner or null), `added`/`removed` (line counts), `added_text`/`removed_text` (the lines, up to 4000 characters each) and `web_url`.
- `GET /monitors/:id/changes` – the same for one monitor.
- `GET /changes/:id` → `{ "change": { "id", "monitor": <Monitor>, "at", "previous_at", "added", "removed", "lines": [ { "type": "add" | "del" | "same" | "gap", "text" } ] } }` (unchanged lines are collapsed into `gap`).
