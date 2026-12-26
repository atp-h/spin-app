# 00 · System Overview (系统概述)

Commit analysed: `4468d20`. All paths are relative to the repository root.

## 1. What the system is

A two-part web app for a friend group:

1. **Spin the wheel**: named wheels with (optionally weighted) items; every spin result is stored and turned into a leaderboard. [VERIFY: backend/server.js:205-301]
2. **Beerpong league**: players, two-player teams ("duo's"), matches, evenings ("sessions"), Elo ratings, a winner-stays-on queue and a knock-out tournament. [VERIFY: backend/server.js:303-680]

The UI text is Dutch (e.g. `'Avond 1'`, `'Gelijkspel is niet mogelijk'`). [VERIFY: backend/server.js:107] [VERIFY: backend/server.js:618]

## 2. Deployment topology

```
 Phone / TV browser (PWA)
        │  HTTP :80
        ▼
 ┌──────────────┐   /api  ──────────────▶ ┌──────────────────────────┐
 │ nginx        │                          │ backend  (node server.js)│
 │ (host, opt.) │   /     ──▶ ┌─────────┐  │ Express :5000            │
 └──────────────┘             │frontend │  │ better-sqlite3 wheels.db │
                              │serve -s │  │ daily backups/ (keep 7)  │
                              │ :3000   │  └──────────────────────────┘
                              └─────────┘
      docker-compose: both containers on network_mode: host
```

| Piece | Evidence |
|-------|----------|
| nginx routes `/api` → `localhost:5000`, `/` → `localhost:3000` | [VERIFY: nginx.conf:1-7] [VERIFY: nginx.conf:13-29] |
| Frontend image: CRA build, served by `serve -s build -l 3000` | [VERIFY: Dockerfile.frontend:1-23] |
| Backend image: `node:18-alpine`, `npm start` on 5000 | [VERIFY: Dockerfile.backend:1-11] |
| Both services use `network_mode: host`; backend gets `APP_PIN`, `CORS_ORIGIN`; `./backend` is bind-mounted to `/app` so `wheels.db` and `backups/` live on the host | [VERIFY: docker-compose.yml:1-21] |
| CI workflow builds `--file Dockerfile` (a file that does not exist; see 06 §D1) | [VERIFY: .github/workflows/docker-image.yml:18] |
| Dev: root `npm run dev` runs backend and frontend with `concurrently`; CRA proxies to `http://localhost:5000` | [VERIFY: package.json:5-9] [VERIFY: frontend/package.json:17] |

nginx is not part of `docker-compose.yml`; it is a sample config for a host-level reverse proxy (`server_name your-domain.com`). [VERIFY: nginx.conf:11]

## 3. Module map (模块关系)

```
backend/server.js ─────────────────────────────────────────────────────────
  schema + migrations (17-110) │ middleware: cors, json, version bump (114-127)
  PIN gate (133-174)           │ wheels/spins (176-301)
  computeStats / Elo (303-378) │ players (380-481) │ teams (483-546)
  sessions (548-579)           │ matches (581-646) │ app_state (648-680)
  runBackup (682-696)          │ listen + backup timer (698-706)

frontend/src
  index.js ── App.js ─┬─ WheelPage.js ─┬─ SpinWheel.js (canvas, math, audio)
   (SW reg)   (context│                ├─ ItemList.js
              toasts, │                ├─ Scoreboard.js
              PIN)    │                └─ Confetti.js
                      ├─ BeerpongScoreboard.js ─┬─ beerpong/PlayTab.js ─┬─ TeamDraw.js (uses SpinWheel)
                      │                         │                       └─ logic.js (pure)
                      │                         ├─ beerpong/StandingsTab.js
                      │                         ├─ beerpong/PlayersTab.js
                      │                         ├─ beerpong/HistoryTab.js
                      │                         └─ beerpong/common.js (Avatar, ScoreEntry, …)
                      ├─ Manual.js, Modal.js, PinPrompt.js, Toasts.js
  api.js  (axios wrapper + PIN header)   hooks.js (live version, AppContext)   utils.js
public/service-worker.js (offline shell)  manifest.json (PWA)
```

Evidence for the tree: [VERIFY: frontend/src/index.js:6-19] [VERIFY: frontend/src/App.js:2-9] [VERIFY: frontend/src/App.js:136-152] [VERIFY: frontend/src/components/WheelPage.js:2-8] [VERIFY: frontend/src/components/BeerpongScoreboard.js:5-9] [VERIFY: frontend/src/components/beerpong/PlayTab.js:6-10] [VERIFY: frontend/src/components/beerpong/TeamDraw.js:3]

## 4. Backend API surface (接口清单)

Every PUT/DELETE has a POST alias "for clients that cannot send PUT/DELETE". [VERIFY: backend/server.js:258-262]
🔒 = `requirePin` (only enforced when `APP_PIN` is set). [VERIFY: backend/server.js:144-166]

| Method & path | Purpose | Evidence |
|---------------|---------|----------|
| GET `/api/version` | change counter for live updates | [VERIFY: backend/server.js:129-131] |
| GET `/api/auth` | `{ pin_required }` | [VERIFY: backend/server.js:168-170] |
| POST `/api/auth/check` | validates `X-App-Pin` | [VERIFY: backend/server.js:172-174] |
| GET `/api/wheels`, GET `/api/wheels/:id` | list / one wheel, `items` JSON-parsed | [VERIFY: backend/server.js:177-203] |
| POST `/api/wheels` | create | [VERIFY: backend/server.js:212-225] |
| PUT `/api/wheels/:id` · POST `…/update` | rename / replace items | [VERIFY: backend/server.js:227-260] |
| 🔒 DELETE `/api/wheels/:id` · POST `…/delete` | delete (spins cascade) | [VERIFY: backend/server.js:245-262] |
| POST `/api/spins` | store one result | [VERIFY: backend/server.js:265-277] |
| GET `/api/wheels/:id/history` | last 20 spins | [VERIFY: backend/server.js:279-286] |
| GET `/api/wheels/:id/leaderboard` | `COUNT(*)` per item | [VERIFY: backend/server.js:288-301] |
| GET `/api/players` | players + derived stats | [VERIFY: backend/server.js:380-386] |
| GET `/api/players/:id/stats` | partners / opponents | [VERIFY: backend/server.js:389-428] |
| POST `/api/players` | create (name, emoji) | [VERIFY: backend/server.js:430-444] |
| POST `/api/players/:id/toggle-presence` | set `is_present` | [VERIFY: backend/server.js:446-456] |
| POST `/api/players/:id/emoji` | set avatar emoji | [VERIFY: backend/server.js:458-467] |
| 🔒 DELETE `/api/players/:id` · POST `…/delete` | delete player | [VERIFY: backend/server.js:469-481] |
| GET `/api/teams` | teams + derived stats | [VERIFY: backend/server.js:484-490] |
| POST `/api/teams` | find-or-create by name, re-link players | [VERIFY: backend/server.js:494-523] |
| 🔒 DELETE `/api/teams/:id` · POST `…/delete` | delete team **and its matches** | [VERIFY: backend/server.js:527-546] |
| GET `/api/sessions` | evenings + match counts | [VERIFY: backend/server.js:549-559] |
| 🔒 POST `/api/sessions` | start a new evening | [VERIFY: backend/server.js:563-579] |
| GET `/api/matches` | last 200, with team names | [VERIFY: backend/server.js:582-600] |
| POST `/api/matches` | record; winner derived from scores | [VERIFY: backend/server.js:603-633] |
| 🔒 DELETE `/api/matches/:id` · POST `…/delete` | delete match | [VERIFY: backend/server.js:635-646] |
| GET / PUT / POST `/api/state/:key` | `queue` or `tournament` JSON doc | [VERIFY: backend/server.js:649-680] |

## 5. Cross-cutting mechanisms

| Mechanism | Summary | Detail in |
|-----------|---------|-----------|
| Live updates | non-GET with status < 400 bumps `dataVersion`; clients poll every 4 s while visible | 02 §2 · [VERIFY: backend/server.js:119-127] [VERIFY: frontend/src/hooks.js:4-38] |
| Optional PIN | timing-safe compare, 5 fails/min lockout per `req.ip` | 05 §1 · [VERIFY: backend/server.js:134-162] |
| Derived stats | stats/Elo recomputed from `matches` on each read | 04 §1 · [VERIFY: backend/server.js:303-305] |
| Backups | `db.backup()` at start and every 24 h, keep newest 7 | 05 §6 · [VERIFY: backend/server.js:682-705] |
| PWA | service worker in production builds only; `/api/*` never cached | 02 §8 · [VERIFY: frontend/src/index.js:13-19] [VERIFY: frontend/public/service-worker.js:1-4] |
| Device-local state | last wheel, elimination mode, sound, stored PIN in `localStorage` | 01 §4 · [VERIFY: frontend/src/components/WheelPage.js:11-12] [VERIFY: frontend/src/App.js:11-17] [VERIFY: frontend/src/api.js:14] |

## 6. Configuration (环境变量)

| Variable | Default | Evidence |
|----------|---------|----------|
| `PORT` | 5000 | [VERIFY: backend/server.js:9] |
| `DB_PATH` | `backend/wheels.db` | [VERIFY: backend/server.js:10] |
| `BACKUP_DIR` | `<dir of DB>/backups` | [VERIFY: backend/server.js:11] |
| `APP_PIN` | empty → PIN off | [VERIFY: backend/server.js:13] |
| `CORS_ORIGIN` | unset → `cors()` default (any origin) | [VERIFY: backend/server.js:115] |
| `BACKUPS` | anything but `off` → enabled | [VERIFY: backend/server.js:702] |
| `REACT_APP_API_URL` | build-time; only used when the page host is `localhost`/`127.0.0.1` | [VERIFY: frontend/src/api.js:3-10] [VERIFY: Dockerfile.frontend:9-10] |

## 7. Tests

| Suite | Runner | Scope | Evidence |
|-------|--------|-------|----------|
| `backend/test/api.test.js` | `node --test` | real Express app on port 0, temp DB, `APP_PIN=1234` | [VERIFY: backend/test/api.test.js:1-27] [VERIFY: backend/package.json:8] |
| `frontend/src/__tests__/*.test.js` | `react-scripts test` | components driven against `createTestServer`, an in-memory imitation of the API | [VERIFY: frontend/src/testServer.js:1-3] |

Tests were **not run** for this analysis: no `node_modules` exist in the checkout.

## Verification checklist

- [x] Every route in `server.js` (`grep -n "app\.(get|post|put|delete)"`) appears in §4.
- [x] Topology rows cite the compose, Docker and nginx files.
- [x] Module tree matches the import statements cited.
