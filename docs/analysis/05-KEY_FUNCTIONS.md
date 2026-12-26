# 05 · Key Functions (关键函数分析)

Commit `4468d20`. Line-by-line walkthroughs of the functions that carry the most behaviour. `computeStats` is covered in 04 §2 and `spin()` in 03 §3-§5.

## 1. `checkPin` / `pinMatches` / `requirePin` (server)

[VERIFY: backend/server.js:133-166]

| Line | Behaviour |
|------|-----------|
| 134-136 | `failedPinAttempts: Map<ip, {count, last}>`, 5 failures, 60 s window |
| 139-141 | `timingSafeEqual` only after a length check. `timingSafeEqual` throws on unequal lengths, so the guard is required. The early length check reveals the PIN length through timing, nothing more. |
| 145 | No `APP_PIN` → always allowed |
| 146 | Bucket key = `req.ip`. Express is not configured with `trust proxy` (no `app.set` call in the file), so behind a proxy this is the proxy's address (06 §D2) |
| 148-151 | Locked: ≥ 5 failures and the last one < 60 s ago → **429**. The attempt is not counted, so the lock ends 60 s after the 5th failure |
| 152-155 | Correct header → clear the bucket, allow |
| 156-159 | Wrong header (present) → `count+1` if the last failure was within 60 s, else restart at 1 |
| 160-161 | Missing or wrong → **401** `{ pin_required: true }`. A *missing* header is not counted as a failure |
| 164-166 | Express middleware wrapper |

`POST /api/auth/check` reuses `checkPin`, so the prompt's check is rate-limited too. [VERIFY: backend/server.js:172-174]

## 2. Version bump middleware

[VERIFY: backend/server.js:118-127]
```js
if (req.method !== 'GET') res.on('finish', () => { if (res.statusCode < 400) dataVersion++; });
```
- Runs on `finish`, so it sees the final status. Failed writes (400/401/404/429/500) do not trigger refetches on other devices.
- Registered before all routes, so it covers every route.

## 3. `addColumn` (migration helper)

[VERIFY: backend/server.js:85-88]
- `PRAGMA table_info(<table>)` → `some(c => c.name === column)`.
- Table, column and definition are put into SQL by string interpolation. Safe here because every argument is a literal in the file. [VERIFY: backend/server.js:89-91]
- Idempotent: running it on every start is harmless.

## 4. `POST /api/teams`: find-or-create + re-link

[VERIFY: backend/server.js:494-523]

| Line | Behaviour |
|------|-----------|
| 496-498 | needs `name` and a non-empty `player_ids` array |
| 501 | `db.transaction` (better-sqlite3: commits on return, rolls back on throw) |
| 502-505 | look up by unique name, else insert |
| 507-511 | delete **all** links of that team, insert the given ones |
| 512 | `Number(teamId)` makes both branches (existing `id` or `lastInsertRowid`) a plain number for the strict `find(t => t.id === teamId)` on line 516 |
| 516 | response = the team's computed stats row (full `computeStats()` run) |
| 518-520 | unknown player id → FK failure → 400 (Dutch message) |

Not validated: `player_ids` element types (a non-existent id is caught by the FK; a duplicate id hits the composite PK and becomes a 500).

## 5. `deleteTeam`

[VERIFY: backend/server.js:525-543]
1. Delete matches where the team is A, B **or winner**. "Winner" is redundant (a winner is always A or B, 04 §10) but harmless.
2. Delete the team. Its `team_players` rows cascade. [VERIFY: backend/server.js:52]
3. Both in one transaction, so there is never a team-less match or an FK error.
4. 404 if the team did not exist. Matches deleted in step 1 would be 0 in that case anyway.
5. Returns `deleted_matches`.

## 6. `runBackup`

[VERIFY: backend/server.js:682-696]
| Step | Detail |
|------|--------|
| mkdir | `recursive: true` |
| name | `wheels-<ISO with : and . replaced by ->.db`, so names sort chronologically |
| copy | `await db.backup(path)`: better-sqlite3's online backup API, safe while the DB is in use |
| prune | keep the newest `BACKUP_KEEP = 7` by name order (`slice(0, -7)` = older ones) |
| errors | logged, never thrown |

Scheduled only when run as the main module and `BACKUPS !== 'off'`: once at start, then every 24 h with `setInterval`. [VERIFY: backend/server.js:698-705] Tests call it directly through the export. [VERIFY: backend/server.js:708] [VERIFY: backend/test/api.test.js:179-184]

## 7. `POST /api/matches`

[VERIFY: backend/server.js:602-633]
| Line | Behaviour |
|------|-----------|
| 604-605 | team ids via `Number()` |
| 607 | `toScore`: `null`/`undefined`/`''` → `NaN`, because `Number('')` would be 0 |
| 611-619 | distinct integer teams; integer scores ≥ 0; no tie |
| 621 | winner derived from the scores |
| 625 | `session_id = currentSession().id`. A session always exists after bootstrap. [VERIFY: backend/server.js:103-110] |
| 628-630 | missing team → FK → 400 |

## 8. `putState`

[VERIFY: backend/server.js:661-677]
- Key whitelist → 404.
- `value` null/undefined → `DELETE` the row (and GET then returns `{value: null}`).
- Otherwise `INSERT … ON CONFLICT(key) DO UPDATE` (SQLite upsert) with `JSON.stringify(value)`.
- The structure of `value` is not validated, so any JSON is stored.

## 9. `withPin` / `ensurePin` (client)

[VERIFY: frontend/src/App.js:45-68]
```
ensurePin(force=false): if !force && (!pinRequired || storedPin) → true
                        else → await PinPrompt (true / false)
withPin(action):
  if !(await ensurePin()) → undefined           (user cancelled)
  try   → await action()
  catch → if pin_required && status 401:
             clear stored PIN; pinRequired = true; ask again (force)
             ok → action()  (second failure propagates)
          else rethrow
```
- `setPinRequired(true)` on a 401 makes the client learn that a PIN was switched on after the page loaded.
- Callers treat `undefined` as "cancelled". The wheel delete timer restores the wheel in that case. [VERIFY: frontend/src/components/WheelPage.js:238-239]

## 10. `useLiveVersion`

[VERIFY: frontend/src/hooks.js:8-38]
- `last` ref keeps the last seen server value; `version` state changes only on a *change after the baseline*.
- `stopped` flag avoids setting state after unmount.
- Errors are swallowed (offline or restarting server) and retried on the next tick.
- `version` lives in `AppContext`, so a change re-renders consumers through the memoised context value. [VERIFY: frontend/src/App.js:28] [VERIFY: frontend/src/App.js:81-84]

## 11. `WheelPage.handleDelete`

[VERIFY: frontend/src/components/WheelPage.js:212-258]
| Step | Detail |
|------|--------|
| 214 | `ensurePin()` up front, so the prompt appears on click, not 6 s later |
| 215-218 | a second delete inside the window flushes the first one immediately |
| 219-224 | remember the index, hide the wheel, select the first remaining one |
| 226-233 | `restore` re-inserts at the original index (clamped) and reselects it |
| 235-245 | after `UNDO_MS = 6000`: `withPin(POST /delete)`; cancelled or error → restore |
| 247-257 | info toast with the "Ongedaan maken" action, shown for the same 6 s |

## 12. `BeerpongScoreboard.recordMatch` / `saveState`

[VERIFY: frontend/src/components/BeerpongScoreboard.js:69-95]
- `recordMatch` repeats the server's checks so the user gets an instant toast, posts, then **awaits `refresh()`** before returning. Callers therefore see fresh stats when they act on `{ id, winner_id }`.
- Returns `null` on failure; every caller checks it before updating a queue or bracket. [VERIFY: frontend/src/components/beerpong/PlayTab.js:176-177] [VERIFY: frontend/src/components/beerpong/PlayTab.js:263-264]
- `saveState` is optimistic; on failure it reloads the server copy.

## 13. `propagate` (bracket)

[VERIFY: frontend/src/components/beerpong/logic.js:78-94]
Deep-copies the rounds (`map(r => r.map(m => ({...m})))`), so the stored bracket object is never mutated; React state and the optimistic `saveState` copy stay consistent. Walk-through: 04 §9.2.

## 14. `TeamDraw` sequencing

[VERIFY: frontend/src/components/beerpong/TeamDraw.js:14-47]
```
start(): drawn = []; running = true; setTimeout(spin, 50)
onSpinEnd(label) → find player by label → drawn += player
effect[drawn, running]: if running && 0 < drawn < 4 → setTimeout(spin, 700)
                        if drawn ≥ 4 → running = false
```
- The 700 ms pause lets the wheel re-render without the drawn player before the next spin. [VERIFY: frontend/src/components/beerpong/TeamDraw.js:25]
- The modal cannot be closed while running (`onClose` is a no-op). [VERIFY: frontend/src/components/beerpong/TeamDraw.js:50]
- Labels are `"<emoji> <name>"`; names are unique in the DB, so a label always maps back to one player. [VERIFY: frontend/src/components/beerpong/TeamDraw.js:11] [VERIFY: backend/server.js:35]

## Verification checklist

- [x] Every table row cites the line range it describes.
- [x] Behaviour claims about better-sqlite3 (`transaction`, `backup`) are limited to what the code relies on.
