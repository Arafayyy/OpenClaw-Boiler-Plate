# Browser Automation Plan

## Goal
Set up browser automation using two tools: **OpenClaw** (AI agent) and **Scrapling** (Python scraping framework). OpenClaw handles AI-driven browser interaction; Scrapling handles programmatic scraping with anti-bot bypass.

---

## Current State

### OpenClaw (Docker) — Partially Working
- **Dashboard**: Running at `http://127.0.0.1:18789/#token=openclaw-local-dev-token-2026`
- **Connection**: Fixed (Docker NAT pairing issue resolved via `trustedProxies` + `allowInsecureAuth`)
- **Permissions**: Fixed (root init + chown handoff to `node` user)
- **Browser**: Chromium + Playwright baked into Docker image via custom `Dockerfile`
- **AI Model**: Switched to Gemini 2.5 Flash (Moonshot key was invalid)
- **Problem**: Gemini responses are slow/timing out — may need model change or timeout tuning

### Scrapling — Not Yet Set Up
- Documentation analyzed from `scrapling.readthedocs.io`
- Not installed yet
- Can integrate with OpenClaw via MCP server

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│                   Your Machine                    │
│                                                   │
│  ┌─────────────────────────────────────────────┐  │
│  │           Docker Container                   │  │
│  │                                              │  │
│  │  OpenClaw Gateway (port 18789)               │  │
│  │    ├── Gemini 2.5 Flash (AI brain)           │  │
│  │    ├── Chromium + Playwright (browser)        │  │
│  │    └── MCP Client (can consume tools)         │  │
│  │                                              │  │
│  └─────────────────────────────────────────────┘  │
│                                                   │
│  ┌─────────────────────────────────────────────┐  │
│  │    Scrapling MCP Server (optional)           │  │
│  │      ├── get / bulk_get (HTTP)               │  │
│  │      ├── fetch / bulk_fetch (Browser)         │  │
│  │      └── stealthy_fetch (Anti-bot)            │  │
│  └─────────────────────────────────────────────┘  │
│                                                   │
│  Dashboard: http://127.0.0.1:18789               │
└──────────────────────────────────────────────────┘
```

---

## Files

```
~/Documents/Learning/Scrapling/
├── Dockerfile                  # alpine/openclaw + Chromium/Playwright
├── docker-compose.yml          # OpenClaw gateway + CLI helper
├── .env                        # Gemini API key, gateway token, Brave key
├── .env.example                # Template for .env
├── config/
│   └── openclaw.json           # Gateway, model, browser, auth config
├── workspace/                  # OpenClaw workspace (agent files)
│
│── (cleanup needed)
├── docker-compose 2.yml        # OLD — delete
├── entrypoint.sh               # OLD — delete
├── config/openclaw.json.bak    # OLD — delete
├── config/openclaw.yml         # OLD — delete
└── config/workspace/           # OLD — Fabrizio's files — delete
```

---

## TODO

### Phase 1: Fix OpenClaw (immediate)
- [ ] Resolve Gemini slow response / timeout issue
  - Option A: Increase timeout in config
  - Option B: Switch to a faster model (Gemini 2.5 Flash should be fast — might be a config issue)
  - Option C: Try a different provider (OpenRouter, Anthropic, etc.)
- [ ] Verify browser automation works: ask agent to open a URL and take a snapshot
- [ ] Clean up old files (docker-compose 2.yml, entrypoint.sh, config/workspace/*, etc.)

### Phase 2: Test Browser Automation
- [ ] Test OpenClaw browser commands via dashboard chat:
  - "Open https://example.com in the browser"
  - "Take a snapshot of the page"
  - "Click on element X"
  - "Type 'hello' into the search box"
- [ ] Test via CLI:
  - `docker compose run --rm openclaw-cli browser start`
  - `docker compose run --rm openclaw-cli browser open https://example.com`
  - `docker compose run --rm openclaw-cli browser snapshot`

### Phase 3: Add Scrapling (optional enhancement)
- [ ] Install Scrapling with AI support: `pip install "scrapling[all]"`
- [ ] Run Scrapling MCP server: `scrapling mcp --http --host 127.0.0.1 --port 8000`
- [ ] Connect OpenClaw to Scrapling MCP server (add MCP config to openclaw.json)
- [ ] Test combined workflow: OpenClaw finds URLs → Scrapling scrapes with anti-bot bypass

### Phase 4: Real Automation Tasks
- [ ] Define target websites and what data to extract
- [ ] Build automation workflows
- [ ] Handle Cloudflare-protected sites via Scrapling's `stealthy_fetch`

---

## Key Config Reference

### openclaw.json (current)
- Gateway: `mode: local`, `bind: lan`, token auth with Docker proxy trust
- Model: `gemini/gemini-2.5-flash`
- Browser: enabled, headless, `openclaw` profile

### .env (current)
- `GEMINI_API_KEY` — Google Gemini 2.5 Flash
- `OPENCLAW_GATEWAY_TOKEN` — dashboard auth
- `BRAVE_API_KEY` — web search

### Docker
- Image: `alpine/openclaw:latest` + Chromium layer
- Volume: `openclaw-data` for persistent state
- Port: `18789` (dashboard + gateway)
- Startup: root → chown → drop to `node` user

---

## Scrapling Quick Reference

### Three Fetcher Tiers
| Tier | Class | Use When |
|------|-------|----------|
| 1 | `Fetcher` | Static HTML, APIs, no JS needed |
| 2 | `DynamicFetcher` | JS-heavy SPAs, need browser rendering |
| 3 | `StealthyFetcher` | Cloudflare, anti-bot, fingerprint detection |

### MCP Server Tools
| Tool | Description |
|------|-------------|
| `get` | Fast HTTP with browser TLS fingerprinting |
| `bulk_get` | Parallel HTTP scraping |
| `fetch` | Browser-based (Chromium) |
| `bulk_fetch` | Parallel browser scraping |
| `stealthy_fetch` | Anti-bot bypass (Cloudflare, canvas, WebRTC) |
| `bulk_stealthy_fetch` | Parallel stealth scraping |
