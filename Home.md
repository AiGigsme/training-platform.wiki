# Training Platform

A reverse-Zoom classroom: students open a URL, launch a lesson that talks to **your** Ollama (or to Grok in xAI's cloud, with your key kept server-side), and share their screen so you can watch and chat. No install on their end — one click to share the screen. Built to extend to remote friends over a private [Tailscale](https://tailscale.com) network. Runs as a single Node process with one dependency (`ws`).

## What it does

- **Student client** (`/`): enter a name, share your screen (desktop browsers), pick a lesson, chat. Phone/tablet students still do lessons + chat and appear as a named tile.
- **Instructor console** (`/console`): a live tile per student screen (WebRTC, student-initiated), chat + activity feed (joins, lesson launches, progress reports), and an `LLM: X running · Y queued` load pill.
- **Shared inference**: lessons call the same-origin `/ollama/*` proxy (with a concurrency queue — *"you're #N in line"*) or the `/grok/*` cloud proxy. The xAI key lives only in the server's `.env`.
- **Lessons** are folders in `training/` — drop in any single-file web app and it appears in the menu.

## Wiki pages

- [[Getting-Started]] — install, configure, first session
- [[Security-Model]] — the trusted-network model, proxy allowlists, instructor token
- [[Architecture]] — how `server.js`, the clients, the queue, and the stores fit together
- [[Lessons]] — writing a lesson: endpoints, queue protocol, progress reporting
- [[Troubleshooting]] — cert warnings, Ollama/Grok failures, token and port issues

The canonical source is the [repo README](https://github.com/AiGigsme/training-platform#readme) and [docs/LESSONS.md](https://github.com/AiGigsme/training-platform/blob/main/docs/LESSONS.md); this wiki mirrors them.
