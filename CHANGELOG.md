# Changelog — OpenClaw Docker Setup

All changes made during the setup session on **2026-02-27**.

---

## Starting Point

Received two docker-compose files from an existing project built for **Fabrizio** (co-working space consultant). The setup was:
- OpenClaw gateway + custom `flow-api` proxy
- Moonshot Kimi K2.5 routed through the proxy
- Telegram/Discord channels configured
- Webflow CMS skills for programmatic SEO
- No browser automation support

---

## Changes Made

### 1. Created `Dockerfile` — Added Browser Support
**Problem**: `alpine/openclaw:latest` has no Chromium or Playwright.
**Fix**: Created a Dockerfile that extends the base image with:
- Xvfb (virtual display)
- Chromium via Playwright
- curl for health checks

### 2. Rewrote `docker-compose.yml` — Clean Setup
**Problem**: Original compose had `flow-api` (missing source), `network_mode: host` (no isolation), 20+ environment vars for someone else's project.
**Fix**: Rewrote with:
- Single `openclaw` gateway service
- `openclaw-cli` helper service for ad-hoc commands
- Named volume `openclaw-data` for persistent state
- Proper Docker bridge networking (no host mode)
- Only essential environment variables

### 3. Fixed Volume Permission Errors
**Problem**: Named Docker volume created as root; `node` user (uid 1000) couldn't write to `/home/node/.openclaw/`. Errors: `EACCES: permission denied, mkdir '/home/node/.openclaw/devices'`
**Fix**: Container starts as `user: "0:0"` (root), runs `chown -R node:node /home/node/.openclaw`, then drops to `node` user via `su -s /bin/sh node`.

### 4. Fixed Read-Only Config Mount
**Problem**: `openclaw.json` was bind-mounted with `:ro` directly into `/home/node/.openclaw/`. The gateway and CLI couldn't write to it, causing `EBUSY` errors when trying to update config.
**Fix**: Mount config to `/tmp/openclaw-seed.json:ro` instead, then `cp` it into the volume on startup. This lets the gateway modify its own copy while preserving the host file as the source of truth.

### 5. Fixed Docker NAT "Pairing Required" Error
**Problem**: Docker NAT makes the gateway see `172.18.0.1` (Docker bridge IP) instead of `127.0.0.1`. Gateway treats this as an external connection requiring device pairing, which the browser can't complete.
**Fix**: Added to `openclaw.json`:
```json
{
  "gateway": {
    "mode": "local",
    "auth": {
      "mode": "token"
    },
    "controlUi": {
      "allowInsecureAuth": true
    },
    "trustedProxies": ["172.16.0.0/12", "192.168.0.0/16"]
  }
}
```
- `mode: "local"` — tells gateway this is a local deployment
- `auth.mode: "token"` — use token auth instead of device pairing
- `trustedProxies` — trusts Docker's internal network ranges
- `allowInsecureAuth` — lets Control UI connect without pairing

### 6. Fixed Dashboard Token Authentication
**Problem**: Opening `http://127.0.0.1:18789/` showed "gateway token missing". `?token=` URL param didn't work.
**Fix**:
- Token URL uses `#token=` (hash fragment), not `?token=` (query param)
- Correct URL: `http://127.0.0.1:18789/#token=openclaw-local-dev-token-2026`
- Token generated via: `docker compose run --rm openclaw-cli dashboard --no-open`

### 7. Switched from Moonshot to Gemini
**Problem**: Moonshot API key returned HTTP 401 against `api.moonshot.cn`. The key only worked through the old `flow-api` proxy which no longer exists.
**Fix**:
- Tested Gemini key — confirmed working
- Updated `openclaw.json`: model changed from `moonshot/kimi-k2.5` to `gemini/gemini-2.5-flash`
- Removed Moonshot provider config
- Updated `.env` and `docker-compose.yml` to use `GEMINI_API_KEY`

### 8. Created `.env` — Clean Environment
**Problem**: Original `.env` had 30+ vars including someone else's Discord tokens, Telegram bots, Webflow API keys, and multiple Moonshot keys.
**Fix**: Stripped down to 3 variables:
- `GEMINI_API_KEY` — AI model
- `OPENCLAW_GATEWAY_TOKEN` — dashboard auth
- `BRAVE_API_KEY` — web search (optional)

---

## Files Created
| File | Purpose |
|------|---------|
| `Dockerfile` | Extends alpine/openclaw with Chromium + Playwright |
| `docker-compose.yml` | Gateway + CLI services |
| `.env` | API keys and tokens |
| `.env.example` | Template for .env |
| `config/openclaw.json` | Gateway, model, browser, auth config |
| `workspace/` | Empty workspace directory |
| `PLAN.md` | Overall browser automation plan |

## Files to Clean Up (old project)
| File | Reason |
|------|--------|
| `docker-compose 2.yml` | Old Fabrizio compose file |
| `entrypoint.sh` | Was for flow-api health check |
| `config/openclaw.json.bak` | Backup of old config |
| `config/openclaw.yml` | Old YAML config |
| `config/workspace/*` | Fabrizio's agent personality/memory (SOUL.md, USER.md, AGENTS.md, etc.) |

---

## Current Status
- **Dashboard**: Connected at `http://127.0.0.1:18789/#token=openclaw-local-dev-token-2026`
- **Model**: Gemini 2.5 Flash (working key, but responses may be slow)
- **Browser**: Chromium + Playwright installed in container
- **Pending**: Test actual browser automation commands, clean up old files
