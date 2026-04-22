# Plan

## Overview

Dynastic Place — a real-time collaborative pixel canvas where users place pixels on a shared 1600×1600 board.

## Goals

- Maintain a stable, performant WebSocket-driven canvas experience
- Support community moderation and admin tooling
- Deliver a playful, accessible interface for all skill levels

## Current Focus

- `feature/shell` — shell/CLI improvements to the server runtime

## Milestones

| Milestone | Status |
|-----------|--------|
| Core canvas & pixel placement | Done |
| User auth (local + OAuth) | Done |
| Achievements & leaderboard | Done |
| Admin dashboard | Done |
| Shell/CLI improvements | In progress |

## Architecture

- **Server**: Node.js (CommonJS), Express, Mongoose, WebSocket (`ws`)
- **Client**: Browserify + Babel bundles under `client/js/`
- **Config**: hot-reloadable via `app.loadConfig()`
- **Real-time**: all pixel broadcasts through `PixelNotificationManager`

## Contributing

Follow the standards in `.claude/rules/claudio-internal-project-standards.md`:
- 4-space indentation, double-quoted strings, no-semicolons (ESLint `standard`)
- New business logic in `util/` managers; controllers handle HTTP only
- All new data models go through Mongoose schemas in `models/`
