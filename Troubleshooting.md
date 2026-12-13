# Troubleshooting

## Quick checks

- `GET /api/health` — `{ok, uptimeSec, peers, queue, chatBacklog, ollama}`: confirms the server is up and whether Ollama was reachable at startup.
- Startup log (`/tmp/tp.log` under launchd) — cert choice, token/key warnings, Ollama probe result.
- `GET /api/activity` — session record (joins/launches/progress); `401` means an instructor token is required (open `/console?token=…` first, or append `?token=`).

## “Ollama not reachable” in a lesson

The host's `ollama serve` isn't running, or `OLLAMA_HOST`/`OLLAMA_PORT` in `.env` point elsewhere. The server stays up; `/api/health` shows `ollama: "unreachable"`. Cloud (Grok) lessons are unaffected.

## Grok lessons return 503

`XAI_API_KEY` is unset. Set it in `.env` and restart with `npm start` (which passes `--env-file-if-exists=.env`). A 403 from `/grok/*` or `/ollama/*` means the path isn't allowlisted — see [[Lessons]] and [[Security-Model]].

## `bad option: --env-file-if-exists`

Your Node is too old. Upgrade to Node 22+ (`nvm use` reads `.nvmrc`).

## Certificate warnings

- **“Not secure” (self-signed) on the LAN** is expected once per student/browser — click through; the page is still a secure context for screen sharing. Fresh certs include the host's hostname/LAN IPs in SANs (delete `certs/cert.pem` + `certs/key.pem` and restart to regenerate). For warning-free access: the Tailscale-hostname cert (recommended remote path) or `scripts/make-local-cert.sh` (mkcert, per-device CA trust). See [[Getting-Started]].
- **Expired-cert errors**: the server detects an expired `certs/ts.crt` at startup, warns, and falls back to the self-signed cert. Renew with `scripts/renew-cert.sh` (needs `TP_DOMAIN` in the environment or `certs/renew.env`).
- The self-signed cert only covers `localhost`/`127.0.0.1` names it was minted for — opening via a name not in its SANs gives a name-mismatch warning; use the hostname/IPs it does cover, or the paths above.

## Instructor console shows 401 / sockets rejected (4401)

That's the token gate: `INSTRUCTOR_TOKEN` is set. Open `/console?token=<INSTRUCTOR_TOKEN>` once in that browser (sets the cookie). Wrong/absent token on the WebSocket gets an `error` message + close 4401.

## Port 8443 already in use

A launchd/systemd-managed instance is probably already running — restart it (`launchctl kickstart -k gui/$(id -u)/com.trainingplatform.server` / `systemctl restart training-platform`) instead of starting a second `npm start`.

## A student tile is frozen / “not sharing yet” forever

The student stopped sharing (browser “Stop sharing”) or never started. The console clears stale frames on track end; use the tile's **Ask to share** (opens their picker) or **Ping**. Phone/tablet students show a `no-share` badge — they can't share from a mobile browser (see [[Architecture]]).

## Chat/activity missing after a restart

Backlog and activity persist in `data/` (check `TP_DATA_DIR`) — but both loads tolerate corruption by starting empty; check file permissions for the service user. The activity file is append-only JSONL; the backlog is capped at the last 50 messages.
