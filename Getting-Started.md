# Getting Started

## Requirements

- **Node 22 or newer** (`npm start` uses `--env-file-if-exists`; older Node fails with `bad option`). With nvm, `nvm use` reads `.nvmrc`.
- **Ollama** running locally (`ollama serve`) — only needed for local lessons.
- Optional: an **xAI API key** for the Grok lessons.

## Run

```bash
git clone https://github.com/AiGigsme/training-platform.git
cd training-platform
cp .env.example .env     # fill in XAI_API_KEY (optional) and INSTRUCTOR_TOKEN (recommended)
npm install              # once
npm start                # HTTPS on :8443, auto-generates a self-signed cert if missing
```

- **Students:** `https://<your-host>:8443/`
- **You (instructor):** `https://<your-host>:8443/console`

At startup the server logs what it found: Tailscale vs self-signed cert, whether `INSTRUCTOR_TOKEN` / `XAI_API_KEY` are set, and an Ollama reachability probe (`Ollama reachable at … (N model(s))` or a warning). `GET /api/health` reports the same state as JSON.

## Instructor token

With `INSTRUCTOR_TOKEN` set in `.env` (generate: `openssl rand -hex 16`), open `/console?token=<value>` once — the server sets an HttpOnly cookie and redirects to the clean URL. Without a token the console is open to anyone who can reach the server (with a loud startup warning): fine only on a fully trusted LAN.

## Certificates: two ways to reach it

- **Same LAN (quickest):** the auto-generated cert is self-signed (fresh certs include this host's hostname + LAN addresses in SANs). Students click through a "not secure" warning once per browser; the page is still a secure context afterward, which is what screen-sharing needs. `scripts/make-local-cert.sh` mints an mkcert cert instead for warning-free LAN access on devices that trust the local CA.
- **Remote via Tailscale (recommended):** a real Let's Encrypt cert for your tailnet hostname — no warning. See the README's service sections (launchd on macOS, systemd on Linux) for the templates and weekly renewal.

An expired Tailscale cert is detected at startup: the server warns and falls back to the self-signed cert rather than serving a hard-to-bypass expiry error.

## First session checklist

1. Start the server; confirm the startup log shows the expected cert and Ollama probe.
2. Open `/console` (with `?token=` the first time) in the instructor browser.
3. Open `/` in a second browser/tab as a student: join with a name, share the screen, launch **Hello, Ollama** and run a prompt.
4. Confirm the console tile shows the shared screen and the chat/activity feed records the launch.

## Tests

```bash
npm run check   # syntax-check server + browser scripts
npm test        # node:test suite against stub Ollama/xAI upstreams (no GPU/key needed)
```
