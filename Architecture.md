# Architecture

One Node process (`server.js`, ~700 lines, one dependency: `ws`) plus the browser clients in `public/`. Lessons are static files under `training/`.

## Server (`server.js`)

- **TLS**: prefers an unexpired Tailscale cert (`certs/ts.crt`/`ts.key`), else an auto-generated self-signed cert (`certs/cert.pem`/`key.pem`, SANs: localhost + hostname + LAN IPs). Expired Tailscale certs are detected at startup and fall back with a warning.
- **HTTP routing**: `/` student client, `/console` instructor console (token gate), `/training/<lesson>/` static lessons (traversal/symlink-safe joins, `_`-prefixed folders unlisted), `/api/lessons`, `/api/health`, `/api/activity`.
- **Ollama proxy + queue** (`/ollama/*`): allowlisted paths only. Heavy endpoints (`generate`, `chat`, `embed*`) run through a concurrency-limited queue (`MAX_CONCURRENT`); streaming waiters receive synthetic `{"queue":{"position":N}}` NDJSON lines (0 = your turn). `stream:false` clients get one clean JSON object. Client disconnects free the slot and abort the upstream generation.
- **Grok proxy** (`/grok/*`): OpenAI-compatible forwarding to `api.x.ai` with the `Authorization` header injected server-side; path-allowlisted to chat/models endpoints; skips the local queue.
- **`/grokc` shim**: Ollama-shaped `GET /api/tags` + `POST /api/chat` translated to/from xAI's OpenAI format, so Ollama-native single-file apps run on Grok unchanged (non-`grok*` model names map to `XAI_MODEL`).
- **WebSocket relay**: peers join as student/instructor (instructor joins token-gated when configured), a dumb relay assigns ids, tracks the roster (with duplicate-name `#id` labels and a client-reported `canShare` capability), and forwards signaling/chat/status/ping/request-share/progress. Instructor-only: `ping`, `request-share`.
- **Stores** (`data/`, gitignored): chat backlog (last 50, seq-numbered, debounced JSON persistence, replayed in the welcome payload) and the activity record (append-only JSONL; in-memory tail of 200 for the console). Both load at boot and tolerate corruption.
- **Startup probe**: logs cert choice, token/key presence warnings, and Ollama reachability; result is surfaced at `/api/health`.

## Clients (`public/`)

- **Student** (`index.html` + `client.js`): name gate (persisted in `localStorage`), screen-share step with self-preview and plain-language error mapping, lesson menu (from `/api/lessons`) into a stage iframe, chat, auto-reconnect with re-offer. Lessons report milestones to the parent via `postMessage` (`tp-progress`), relayed to the activity record.
- **Instructor console** (`console.html` + `console.js`): one tile per student answering their WebRTC offer, roster/count/queue pills, per-tile Ping / Ask-to-share, chat + activity history (`/api/activity`, de-duped by timestamp), keyboard-operable tiles.

## WebRTC model

Students hold the screen track, so **the student initiates** the offer to each instructor; the console answers. `iceServers` is empty on purpose — on a LAN (and over Tailscale) host candidates connect directly, no STUN/TURN needed. Share is video-first (audio attempted; consoles unmute tiles that receive an audio track).

## Why phones can't share their screen

`getDisplayMedia` doesn't exist in mobile browsers (iOS Safari, Android Chrome) — Zoom can only do it as a native app with OS frameworks. Zero-install web tradeoff: desktop students share screens; phone students do lessons + chat and appear as a named tile (badged `no-share` on the console).
