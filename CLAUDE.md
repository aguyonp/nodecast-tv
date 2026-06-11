# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # Production server
npm run dev        # Dev server with auto-reload (node --watch)
```

No build step. No test runner. No linter configured.

Node.js `>=18.0.0` required. FFmpeg must be installed for transcoding.

## Architecture

Web-based IPTV player. Node.js/Express backend + Vanilla JS SPA frontend. No framework on either side.

### Dual Database Strategy

Two databases serve different purposes — don't conflate them:

- **`data/db.json`** (via `server/db.js`): config-layer data — sources, users, favorites, hidden items, app settings. JSON file, fast for small records.
- **`data/content.db`** (via `server/db/sqlite.js`): content-layer data — channels, categories, EPG programs, sync status. SQLite with WAL mode, indexed for high-volume queries over thousands of channels.

### Service Layer (`server/services/`)

- **syncService.js** — background sync orchestration; fetches playlists and EPG on schedule, writes to SQLite
- **xtreamApi.js** — Xtream Codes API client
- **m3uParser.js** — streaming M3U parser (handles multi-GB playlists)
- **epgParser.js** — XMLTV EPG parser
- **transcodeSession.js** — FFmpeg session lifecycle: create, seek, cleanup HLS sessions
- **hwDetect.js** — GPU hardware detection (NVENC, VAAPI, QuickSync)
- **m3uXtreamAdapter.js** — adapts Xtream API responses to M3U format
- **cache.js** — request-level caching

### Stream Pipeline

For playback: probe stream codec → decide transcode/remux → start FFmpeg HLS session → serve to frontend via HLS.js.

Key route files: `server/routes/proxy.js` (823 lines, stream proxying + CORS bypass), `server/routes/transcode.js`, `server/routes/remux.js`, `server/routes/probe.js`.

### Authentication (`server/auth.js`)

Passport.js with three strategies:
- **Local** — username/password with bcrypt
- **JWT** — token-based, 24h expiry
- **OpenID Connect** — SSO (Authentik, Keycloak, etc.)

First-run setup creates admin account. Role-based: admin vs viewer.

### Plugin System (`server/plugins/`)

Auto-loads `.js` files from that directory. Each plugin exports a function `(app, services)` and optionally an async `init()` / `shutdown()` hook. See `server/plugins/PLUGINS.md` for patterns.

### Frontend SPA (`public/`)

Vanilla ES6+. Router-based navigation — no framework. Key files:
- `public/js/app.js` — main controller, router
- `public/js/api.js` — fetch wrapper with automatic JWT injection from localStorage
- `public/js/components/VideoPlayer.js` — HLS.js playback, custom controls (1530 lines)
- `public/js/components/EpgGuide.js` — EPG grid
- `public/js/components/ChannelList.js` — virtual scrolling for 7000+ channels
- Pages under `public/js/pages/`

### Environment Variables

Key vars (set in `.env` or Docker env):
- `PORT` — server port (default 3000)
- `JWT_SECRET` — required for production
- `DATA_DIR` — path to persistent storage (default `./data`)
- `OIDC_*` — OIDC provider config for SSO

## Key Constraints

- **Hybrid DB**: config writes go to `db.js` (JSON), content writes go to `sqlite.js`. Don't mix.
- **Streaming routes** (`proxy.js`, `transcode.js`) handle backpressure manually — be careful with async changes there.
- **Plugin security**: plugins run with full server access; treat as trusted internal code.
- **No frontend bundler**: frontend JS is plain ES6 modules served directly. No tree-shaking, no minification.
