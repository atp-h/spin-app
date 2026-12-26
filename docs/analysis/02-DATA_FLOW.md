# 02 · Data Flow (数据流分析)

Commit `4468d20`. Each flow follows the actual call path from UI event → `api.js` → route → SQLite → response → state update.

## 1. Request plumbing

```
component ──api.get/post/put──▶ axios(API_BASE_URL + url, { headers: { X-App-Pin } })
```
- `API_BASE_URL` is `''` (relative) on any host other than `localhost`/`127.0.0.1`. On localhost it is `REACT_APP_API_URL`, or `http://localhost:5000` when that is unset. [VERIFY: frontend/src/api.js:3-10]
- The stored PIN goes on every request, not only on protected ones. [VERIFY: frontend/src/api.js:33-40]
- There is no `api.delete`: the frontend uses the POST `/delete` aliases. [VERIFY: frontend/src/api.js:36-40] [VERIFY: frontend/src/components/beerpong/HistoryTab.js:37]

## 2. Live updates (multi-device sync)

```
 device A: POST /api/matches ──▶ server: res 'finish', status<400 ──▶ dataVersion++
 device B: every 4 s (if visible) GET /api/version ──▶ value changed?
              └─ yes ─▶ setVersion(v) ─▶ AppContext.version changes
                         └─ useOnRemoteChange(version, effect) ─▶ refetch
```
| Step | Evidence |
|------|----------|
| Counter starts at `Date.now()`, so a restarted server never repeats an old value | [VERIFY: backend/server.js:119] |
| Bump after a successful non-GET response | [VERIFY: backend/server.js:120-127] |
| Poll every `POLL_MS = 4000`, skipped while hidden, also checked on `visibilitychange` | [VERIFY: frontend/src/hooks.js:4] [VERIFY: frontend/src/hooks.js:13-29] |
| First answer is only a baseline (no refetch on mount) | [VERIFY: frontend/src/hooks.js:19-21] |
| `useOnRemoteChange` skips `null` and keeps the latest callback in a ref | [VERIFY: frontend/src/hooks.js:41-47] |
| WheelPage ignores changes while a spin is running | [VERIFY: frontend/src/components/WheelPage.js:103-108] |
| Beerpong reloads everything | [VERIFY: frontend/src/components/BeerpongScoreboard.js:56] |

The device that made the change also sees the bump on its next poll and refetches what it already updated: harmless duplicate work.

## 3. Spin flow

```
click canvas / SPIN hub
  └─ SpinWheel.spin(): pickWeighted → target angle → rAF animation (see 03)
       └─ on finish: onSpinEnd(label, color)
            └─ WheelPage.handleSpinResult
                 ├─ setSelectedResult(...)  → result modal + confetti
                 ├─ POST /api/spins {wheel_id, item}  → INSERT spins
                 └─ fetchScoreboard → GET history + leaderboard
close modal (elimination on) → elimination[wheelId].removed += label  (localStorage)
```
[VERIFY: frontend/src/components/SpinWheel.js:277-337] [VERIFY: frontend/src/components/WheelPage.js:296-314] [VERIFY: backend/server.js:265-277]

The client picks the winner; the server stores whatever label it is sent and never checks it against the wheel's items. [VERIFY: backend/server.js:267-272]

## 4. Wheel editing

| Action | Path | Evidence |
|--------|------|----------|
| Edit items | optimistic `setWheels`, then POST `/update` with the full list; on error toast + refetch | [VERIFY: frontend/src/components/WheelPage.js:173-183] |
| Create | POST `/api/wheels` `{name, items: []}`, select it, open the editor | [VERIFY: frontend/src/components/WheelPage.js:185-199] |
| Duplicate | POST with `"<name> (kopie)"` and the same items | [VERIFY: frontend/src/components/WheelPage.js:201-210] |
| Fill from players | GET `/api/players`, keep `is_present`, label `"<emoji> <name>"`, save, clear elimination | [VERIFY: frontend/src/components/WheelPage.js:280-294] |

### 4.1 Delete with undo

```
handleDelete
  ├─ ensurePin()  (may open the PIN prompt)
  ├─ flush any earlier pending delete immediately
  ├─ hide wheel locally, select next
  ├─ timer(6 s) ─▶ withPin(POST /delete)  ─ cancelled PIN / error ─▶ restore()
  └─ toast "verwijderd" with "Ongedaan maken" ─▶ clearTimeout + restore()
unmount during window ─▶ POST /delete immediately (fire-and-forget)
```
[VERIFY: frontend/src/components/WheelPage.js:212-258] [VERIFY: frontend/src/components/WheelPage.js:120-130]
While a delete is pending, `fetchWheels` filters that id out, so a live refresh does not bring it back. [VERIFY: frontend/src/components/WheelPage.js:67-69]

## 5. PIN gate

```
protected UI action ─▶ withPin(action)
   ensurePin(): no PIN configured or PIN stored? ─▶ go
                otherwise ─▶ PinPrompt ─▶ POST /api/auth/check (header = typed PIN)
                                           ok ─▶ store in localStorage, resolve true
   action() ─▶ 401 with pin_required ─▶ clear stored PIN, ask once more, retry once
```
| Step | Evidence |
|------|----------|
| `pinRequired` comes from GET `/api/auth` on mount | [VERIFY: frontend/src/App.js:30-34] |
| Prompt resolver kept in state, resolved by `PinPrompt.onDone` | [VERIFY: frontend/src/App.js:45] [VERIFY: frontend/src/App.js:148-150] |
| `ensurePin` / `withPin` | [VERIFY: frontend/src/App.js:47-68] |
| Prompt validates against the server before storing | [VERIFY: frontend/src/components/PinPrompt.js:12-26] |
| Server side: `checkPin` / `requirePin` | [VERIFY: backend/server.js:144-166] |

A 429 (lockout) has `pin_required` but is not 401, so `withPin` re-throws it and the caller shows the error toast. [VERIFY: frontend/src/App.js:60] [VERIFY: backend/server.js:149]

## 6. Beerpong flows

### 6.1 Load

Six parallel GETs (`players`, `teams`, `matches`, `sessions`, `state/queue`, `state/tournament`) into one `data` object. [VERIFY: frontend/src/components/BeerpongScoreboard.js:27-50]
`players` and `teams` each run `computeStats()` separately, so one load replays the whole match history twice. [VERIFY: backend/server.js:382] [VERIFY: backend/server.js:486]

### 6.2 Team identity: `ensureTeam`

```
playerIds ─▶ look up players ─▶ name = sorted names joined " & "
          ─▶ POST /api/teams { name, player_ids: sorted }
               server: find team by name, or INSERT
                       DELETE team_players for it; INSERT each player
               ─▶ team row with stats
```
[VERIFY: frontend/src/components/BeerpongScoreboard.js:58-67] [VERIFY: frontend/src/components/beerpong/logic.js:34-35] [VERIFY: backend/server.js:492-523]

### 6.3 Record a match

```
recordMatch(a, b, sA, sB)
  ├─ client check: a≠b, scoreProblem(sA,sB)        (logic.js)
  ├─ POST /api/matches
  │    server: numbers, a≠b, integers ≥ 0, no tie
  │            winner = sA > sB ? a : b ; session_id = current session
  │            INSERT  → { id, winner_id }
  └─ await refresh()  → standings recomputed server-side
```
[VERIFY: frontend/src/components/BeerpongScoreboard.js:69-84] [VERIFY: frontend/src/components/beerpong/logic.js:6-12] [VERIFY: backend/server.js:602-633]

All three play modes call `recordMatch`: quick match [VERIFY: frontend/src/components/beerpong/PlayTab.js:58-66], queue [VERIFY: frontend/src/components/beerpong/PlayTab.js:174-182], tournament [VERIFY: frontend/src/components/beerpong/PlayTab.js:261-267]. So does manual entry in History. [VERIFY: frontend/src/components/beerpong/HistoryTab.js:24-32]

### 6.4 Shared documents (queue / tournament)

```
saveState(key, value): setData optimistic ─▶ PUT /api/state/:key {value}
                        server: value null → DELETE row, else UPSERT JSON
                        error ─▶ toast + refresh()
```
[VERIFY: frontend/src/components/BeerpongScoreboard.js:86-95] [VERIFY: backend/server.js:661-680]
Whole-document writes, "last write wins". [VERIFY: backend/server.js:648]

Queue: after a match the client computes `queueAfterMatch` and saves the whole queue. [VERIFY: frontend/src/components/beerpong/PlayTab.js:178-179]
Tournament: after a match the client computes `recordBracketResult` and saves the bracket. [VERIFY: frontend/src/components/beerpong/PlayTab.js:266]
Match insert and document save are two separate requests. If the second fails, the match is stored but the queue or bracket does not move (see 06 §D5).

### 6.5 New evening

PlayersTab → confirm → `withPin(POST /api/sessions)` → in one transaction: insert session `"Avond N+1"` (or given name), set all players absent, delete `queue` and `tournament`. [VERIFY: frontend/src/components/beerpong/PlayersTab.js:67-76] [VERIFY: backend/server.js:561-579]
"Tonight" stats then start from zero because they compare against the newest session id. [VERIFY: backend/server.js:316] [VERIFY: backend/server.js:341]

### 6.6 Presence toggle

Optimistic `localPresence[id]` override, then POST, `refresh()`, and the override is dropped in `finally`. [VERIFY: frontend/src/components/beerpong/PlayersTab.js:30-44]

## 7. Deletion side effects (server)

| Delete | Effect | Evidence |
|--------|--------|----------|
| wheel | spins cascade | [VERIFY: backend/server.js:30] |
| player | `team_players` links cascade; teams and matches stay, so the player's history disappears from player stats | [VERIFY: backend/server.js:53] [VERIFY: backend/server.js:469-478] |
| team | deletes every match where it is A, B or winner, then the team (one transaction) | [VERIFY: backend/server.js:527-543] |
| match | single row | [VERIFY: backend/server.js:635-643] |

## 8. Service worker (offline shell)

| Request | Strategy | Evidence |
|---------|----------|----------|
| non-GET, cross-origin, `/api/*` | not intercepted | [VERIFY: frontend/public/service-worker.js:24] |
| navigation | network first; copy saved as `/`; offline → cached `/` | [VERIFY: frontend/public/service-worker.js:26-36] |
| `/static/*`, `*.png`, `*.json` | cache first, cache on OK | [VERIFY: frontend/public/service-worker.js:39-49] |
| install / activate | precache shell, `skipWaiting`, drop other cache names, `clients.claim` | [VERIFY: frontend/public/service-worker.js:5-19] |

Registered only when `NODE_ENV === 'production'`. [VERIFY: frontend/src/index.js:15-19]

## 9. Backups

On start (unless `BACKUPS=off`) and every 24 h: `db.backup()` to `backups/wheels-<ISO stamp>.db`. The files are then sorted by name and all but the newest 7 are deleted. [VERIFY: backend/server.js:682-705]

## Verification checklist

- [x] Each arrow above maps to a cited call site.
- [x] Server effects quoted from the SQL in the route handlers.
- [x] Effects that span two requests (match + document save) marked as such.
