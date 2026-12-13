# Security Model

This platform is designed for a **trusted network** (your LAN, or Tailscale). It is not hardened for direct public-internet exposure — do not port-forward it.

## Principles

- **Keys never leave the server.** The xAI key lives only in `.env` (gitignored) and is injected into `/grok/*` requests server-side; browsers only ever see same-origin paths. Anyone who can *reach* the proxy can *spend* the key's quota (without seeing the key) — keep the proxy private and set a spend cap in the xAI console.
- **Proxies are allowlisted.** `/ollama/*` exposes only inference/read endpoints (`generate`, `chat`, `embed*`, `show`, `tags`, `ps`, `version`). Model administration (`pull`/`push`/`delete`/`create`/`copy`) and non-GET/POST methods are blocked — manage models on the host directly. `/grok/*` is restricted to the chat/models endpoints; `/grokc` serves only `GET /api/tags` and `POST /api/chat`. Ollama itself can stay bound to localhost.
- **The instructor role needs the token** when `INSTRUCTOR_TOKEN` is set: both the `/console` page and WebSocket instructor joins are gated (cookie or `?token=`). Students need no credentials — joining is meant to be frictionless — so the network perimeter (LAN/Tailnet ACLs) is the classroom door. Expect name impersonation to be possible on a hostile shared network; duplicate names are labelled `#<id>` so tiles stay distinguishable.
- **Abuse bounds:** request bodies are capped (`MAX_BODY_BYTES`, 413 over limit), upstream calls time out (`PROXY_TIMEOUT_MS`) so a hung generation can't hold a queue slot forever, heavy inference is concurrency-limited, and static lesson serving blocks path traversal, symlink escapes, and malformed-encoding crashes.

## Data at rest

- `data/chat-backlog.json` — last 50 chat messages (replayed to late joiners).
- `data/activity.jsonl` — append-only session record (joins, leaves, lesson launches, progress reports, renames with timestamps), served at `GET /api/activity` (token-gated when a token is set).

Both live in the gitignored `data/` directory (override with `TP_DATA_DIR`). Treat them as session logs: they contain student names and chat text.

## Warnings, honestly

- Anyone reaching the server can use the local GPU queue and, if Grok is configured, spend xAI quota. That is the design trade for zero-install students; the mitigation is network privacy + token + spend caps.
- Lesson pages run same-origin JavaScript in the student's browser and can call `/ollama/*` / `/grok/*` by design. Only drop in lessons you trust.
- If you need internet-facing deployment, put this behind your own authenticated reverse proxy and treat the built-in token as defense-in-depth, not the barrier.
