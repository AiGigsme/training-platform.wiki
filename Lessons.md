# Lessons

Condensed from the canonical [docs/LESSONS.md](https://github.com/AiGigsme/training-platform/blob/main/docs/LESSONS.md) in the repo — that file wins on details.

## Contract

A lesson is a folder in `training/` with an `index.html`; it appears in the student menu automatically. Optional `lesson.json` (`{"title", "description"}`) customises the menu card. Folders starting with `_` are scaffolding and never listed — `training/_template/` is a copy-me starter (model picker, queued streaming reader, progress buttons). Bundled examples: `hello-ollama`, `hello-grok`.

## Model access (same-origin only)

Lessons call relative paths; the host proxies and injects keys server-side.

- **Ollama**: `GET /ollama/api/tags|ps|version`, `POST /ollama/api/show`, and queued `POST /ollama/api/generate|chat|embeddings|embed`. Everything else (model admin included) is `403`.
- **Queue protocol**: for streaming requests, handle injected NDJSON lines `{"queue":{"position":N}}` (`N>0` = waiting position, `0` = your turn). `stream:false` requests get a single JSON object with no queue lines.
- **Grok**: `GET /grok/v1/models`, `POST /grok/v1/chat/completions` (SSE `data:` lines ending in `[DONE]`), plus allowlisted completions/embeddings/responses. `503` when no key is configured.
- **`/grokc` shim**: Ollama-shaped `GET /api/tags` + `POST /api/chat` translated to Grok (non-`grok*` model names map to the host's `XAI_MODEL`) — for running Ollama-native single-file apps on Grok unchanged.

## Reporting progress

From lesson JS:

```js
window.parent.postMessage({ type: 'tp-progress', text: 'finished step 2' }, window.location.origin);
```

The student client verifies source+origin, relays to the server, and it appears in the student's chat, the instructor's live activity feed (`📈`), and the persistent record (`data/activity.jsonl` / `GET /api/activity`). Lesson launches are recorded automatically; only in-lesson milestones need this.

## Constraints to design around

- **No camera/mic/geolocation** — host `Permissions-Policy` denies them on lesson pages too.
- **Clipboard** rides the stage iframe's `allow` attribute.
- **Screen-share legibility**: the instructor sees ~15 fps, possibly scaled down; phone students may not share at all. Keep text large, avoid hover-only interactions.
- **Errors** are JSON `{error}` with honest statuses (403 allowlist, 413 body cap, 502 upstream down, 503 no key). Show them; don't blind-retry.
- Render server-provided names (model lists) with `textContent`, never `innerHTML`.

## Dropping in an existing app

Save any self-contained HTML app as `training/<id>/index.html` and point its backend at `/ollama` (local) or `/grokc` (Grok). [C0fi](https://github.com/AiGigsme/c0fi) (MIT) is a known-good example. Such copies are operator content — the repo gitignores `training/c0fi-grok/` and `training/c0fi-ollama/` by default.
