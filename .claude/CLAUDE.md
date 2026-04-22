# Dynastic Place

An open-source clone of Reddit's r/place — a collaborative pixel canvas served by a Node.js / Express / MongoDB backend with a realtime uws WebSocket layer and a Pug-rendered frontend. This CLAUDE.md is the load-every-session orientation file for working on this codebase.

## Quick Start

Node 8+ and a running MongoDB instance are required. Copy the example config before the first run.

```bash
# First-time setup
cp config/config.example.js config/config.js
# edit config/config.js — set a strong `secret`, point `database` at your Mongo

yarn install

# Run the server (no `dev` script is defined; app.js is the entry point)
node app.js

# Lint
yarn lint
```

There is no configured test runner — the `test` script in `package.json` is an intentional placeholder that exits non-zero. CI only enforces lint.

## Project Structure

- `app.js` — entrypoint. Wires the config loader, managers, HTTP + WebSocket servers, Passport, and the module system together on a single `app` object that is passed through the rest of the code.
- `controllers/` — request handlers grouped by feature (auth, achievements, admin actions, board image, chat, OAuth, TOTP, warps, moderation, etc.). Each file exports controller functions consumed by `routes/`.
- `routes/` — thin Express routers: `public.js`, `api.js`, `admin.js`, `oauth.js`. They map URLs to controller methods and apply middleware.
- `models/` — Mongoose schemas: `user`, `pixel`, `chatMessage`, `access`, `action`, `report`, `warp`.
- `util/` — long-lived managers instantiated from `app.js` (`PaintingManager`, `HTTPServer`, `WebsocketServer`, `ModuleManager`, `LeaderboardManager`, `UserActivityManager`, `PixelNotificationManager`, `ChangelogManager`, `ActionLogger`, `RatelimitStore`, `JavaScriptProcessor`, `TOSManager`, `TemporaryUserInfo`, `ResponseFactory`, `DataModelManager`, `Markdown`, `logger`, `passport`) plus a `Sockets/` subfolder for socket-event handlers.
- `views/` — Pug templates split into `public/`, `admin/`, `errors/`, with shared `layout.pug` and `admin_layout.pug`.
- `client/js/` — client-side JavaScript source compiled through Gulp (Babel + Browserify + Uglify) into `public/js/`.
- `public/` — static assets served by Express (`css/`, `img/`, `js/` — the last is the Gulp build output).
- `config/` — `config.example.js`, `achievements.js`, example TOS and community guidelines. Real `config.js` is gitignored.
- `changelogs/` — per-version JSON entries (`1.json` … `16.json`) surfaced in-app by `ChangelogManager`.
- `scripts/` — one-off maintenance scripts (`migrate-ips.js`, `resize.js`).

## Stack

- **Node.js 8+** with **CommonJS** modules. Server code is plain Node; client code is transpiled.
- **Express 4** — HTTP framework. Middleware: `helmet`, `morgan`, `body-parser`, `cookie-session`, `csurf`, `express-recaptcha`, `express-brute-mongoose` for rate-limited brute-force protection.
- **MongoDB via Mongoose 4** — all persistence. `mongoose-datatables` powers server-side DataTables paging in the admin UI.
- **uws 9.x** — the realtime WebSocket layer used by `WebsocketServer` and `util/Sockets/*` to broadcast pixel placements.
- **Passport** — authentication, with local, JWT, Discord, Facebook, GitHub, Google, Microsoft, Reddit, and Twitter strategies all wired behind config flags. `jwt-simple` signs session tokens; `bcrypt` hashes passwords; `speakeasy` + `qrcode` implement TOTP 2FA.
- **Pug** — server-side templating for `views/`.
- **Gulp + Babel (es2015/2016/2017) + Browserify + gulp-uglify + gulp-sourcemaps** — the client JS build pipeline.
- **pajk-lwip** — native image manipulation for the board PNG.
- **raven** — Sentry client, wired through `util/logger` and `app.reportError`.
- **cachet-api** — optional uptime-metric reporting (keys in config).
- **marked** — Markdown rendering (TOS, community guidelines, changelogs).
- **ESLint 3** with `eslint-config-standard` + `eslint:recommended`, plus the `standard` and `promise` plugins.

## Conventions

These are the conventions visible in the current code. Treat them as the floor — richer topic-specific rules belong in a Memory Bank file, not here.

1. **CommonJS everywhere on the server.** Use `require` / `module.exports`. ES modules are not configured. Only `client/js/` goes through Babel; `app.js`, `controllers/`, `routes/`, `models/`, `util/` run as-is on Node.
2. **4-space indentation, double-quoted strings, no semicolon rule enforced by `standard` except where overridden.** `.eslintrc.json` sets `indent: ["error", 4]` and relaxes `no-undef` and `no-console`. Match the surrounding file when in doubt.
3. **Single `app` object threads dependencies.** Managers are constructed in `app.js` with `new Thing(app)` (or factory `Thing(app)`) and read from `app.config`, `app.logger`, `app.paintingManager`, etc. Don't introduce module-level singletons that bypass this — extend the `app` object instead.
4. **Config is reloadable.** `app.loadConfig()` re-requires `config/config.js` and only restarts the server when `secret`, `database`, or `boardSize` change. New config fields should fit this contract: mutable at runtime unless they affect persistent state.
5. **Feature flags gate integrations.** OAuth strategies, reCAPTCHA, Cachet, and Raven all read `enabled` / key fields from `app.config` and no-op when absent. Follow the same pattern for any new external service.
6. **Controllers stay controller-shaped.** Files in `controllers/` export request handlers; heavy lifting (board state, websockets, rate limiting, changelogs) lives in the matching `util/` manager. Keep that split when adding features.
7. **Mongoose is the data boundary.** New persistence goes through a schema in `models/`. Use `mongoose-datatables` when exposing a collection to the admin DataTables UI.
8. **WebSocket events flow through `util/Sockets/`.** Don't broadcast from controllers directly — go through `app.websocketServer` / `PixelNotificationManager` so reconnect and auth logic stay centralized.
9. **Errors go through `app.reportError` / `app.logger`.** That routes them to Raven when configured. Avoid bare `console.error` in new code (the lint rule allows it, but the logger is the convention).
10. **Client bundles are built, not hand-edited.** Edit sources under `client/js/` and rebuild via Gulp; never patch the compiled output in `public/js/`.
