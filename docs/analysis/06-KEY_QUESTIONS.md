# 06 · Key Questions, Defects & Pitfalls (问题解答)

Commit `4468d20`. Part A answers design questions. Part B lists defects found in this analysis, ordered by impact. Every item cites code. Nothing here has been fixed: this is a documentation-only pass.

## Part A: Why / How

**Q1. Why compute stats on every read instead of storing them?**
So they "can never drift from the match history". Deleting a match or a team needs no repair logic, and Elo stays consistent with the order of matches. [VERIFY: backend/server.js:303-305] The cost is a full replay per request (04 §1). At friend-group scale that is cheap; it would need caching or incremental Elo at thousands of matches.

**Q2. Why does the client pick the spin winner instead of the animation deciding it?**
The winner is drawn by weight first, then the animation is solved to land on it (03 §3). The probability is then exactly `w/W`, independent of frame timing or easing rounding. [VERIFY: frontend/src/components/SpinWheel.js:288-292]

**Q3. Why are weight-1 items stored as plain strings?**
Compatibility with wheels created before weights existed. The server accepts both forms. [VERIFY: frontend/src/components/WheelPage.js:30-31] [VERIFY: backend/server.js:205-210]

**Q4. Why POST aliases for PUT/DELETE?**
"For clients that cannot send PUT/DELETE"; the frontend uses only the POST forms. [VERIFY: backend/server.js:258] [VERIFY: frontend/src/api.js:36-40]

**Q5. How do several phones stay in sync without WebSockets?**
A global change counter polled every 4 s (02 §2). It is simple and works through any proxy. The trade-offs are up to ~4 s latency and that any change refetches everything a page shows. [VERIFY: backend/server.js:118-131] [VERIFY: frontend/src/hooks.js:4]

**Q6. What does the PIN protect, and what doesn't it?**
Protected: delete wheel / player / team / match, start a new evening. [VERIFY: backend/server.js:261-262] [VERIFY: backend/server.js:480-481] [VERIFY: backend/server.js:545-546] [VERIFY: backend/server.js:563] [VERIFY: backend/server.js:645-646]
Not protected, though just as destructive in effect:
- Replacing a wheel's items with `[]` (an empty list is valid). [VERIFY: backend/server.js:206] [VERIFY: backend/server.js:259-260]
- Clearing the queue or tournament (`value: null`). [VERIFY: backend/server.js:665-666]
- Re-linking a team to other players (04 §3.5). [VERIFY: backend/server.js:507-511]

The PIN is a guard against accidental deletes in a trusted group, not access control.

**Q7. What does "tonight" mean?**
Matches whose `session_id` equals the newest session. A new evening is started by hand (🌙 Nieuwe avond), not by the clock. [VERIFY: backend/server.js:112] [VERIFY: backend/server.js:341] [VERIFY: frontend/src/components/beerpong/PlayersTab.js:67-76]

**Q8. Why do team names matter so much?**
A team *is* its name: find-or-create by name, with the name derived from the sorted member names. That makes "same two players = same team" hold without a separate lookup on member ids. [VERIFY: frontend/src/components/beerpong/logic.js:34-35] [VERIFY: backend/server.js:502-505]

**Q9. Why does deleting a team delete matches?**
`matches` has FKs to `teams` without cascade, so the team row cannot go while matches reference it. The handler deletes the matches explicitly, and the UI warns first. [VERIFY: backend/server.js:525-533] [VERIFY: frontend/src/components/beerpong/StandingsTab.js:89-92]

**Q10. How do I reset everything for a new night without losing history?**
Start a new evening. It sets everyone absent and clears the queue and tournament; matches and all-time ratings stay. [VERIFY: backend/server.js:561-572]

**Q11. Where is data on a Docker host, and how do I restore a backup?**
`./backend` is bind-mounted, so `backend/wheels.db` and `backend/backups/wheels-*.db` are on the host. [VERIFY: docker-compose.yml:18-21] [VERIFY: backend/server.js:10-11] To restore, stop the backend and copy a backup over `wheels.db`. Each backup is a complete SQLite file made by `db.backup()`. [VERIFY: backend/server.js:687]

**Q12. Why is the service worker off in development?**
"In development the service worker would cache the dev server's bundle and hide your changes." [VERIFY: frontend/src/index.js:13-15]

## Part B: Defects and risks found

Impact: 🔴 broken now · 🟠 wrong in realistic use · 🟡 edge case / hygiene.

### D1 🔴 CI workflow builds a Dockerfile that does not exist
`docker build . --file Dockerfile` [VERIFY: .github/workflows/docker-image.yml:18], but the repo only has `Dockerfile.backend` and `Dockerfile.frontend` (`git ls-files` shows no `Dockerfile`). Every push to `main` and every PR therefore fails the "Docker Image CI" job. [VERIFY: .github/workflows/docker-image.yml:3-7]
**Fix:** build both files (e.g. a matrix over `backend`/`frontend` with `--file Dockerfile.${{ matrix.target }}`), or run `docker compose build`. Consider adding `npm test` jobs as well.

### D2 🟠 PIN lockout is shared by every client behind the proxy
The bucket key is `req.ip` [VERIFY: backend/server.js:146]. `server.js` never sets `trust proxy` and `nginx.conf` sends no `X-Forwarded-For` [VERIFY: nginx.conf:13-20]. With the documented nginx → `localhost:5000` setup, every request therefore arrives from the proxy's loopback address. Five wrong PINs from **anyone** lock **everyone** out of protected actions for 60 s (429). [VERIFY: backend/server.js:148-151]
**Fix:** `app.set('trust proxy', 'loopback')` plus `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` in nginx.
Related 🟡: `failedPinAttempts` entries are removed only after a correct PIN, so the map keeps one entry per distinct failing IP for the process lifetime. [VERIFY: backend/server.js:153] [VERIFY: backend/server.js:158]

### D3 🟠 Recording a match and advancing the queue/bracket are not atomic, and concurrent writers overwrite each other
The match is saved first, then the whole queue or bracket document is PUT. [VERIFY: frontend/src/components/beerpong/PlayTab.js:176-179] [VERIFY: frontend/src/components/beerpong/PlayTab.js:263-266]
- If the second request fails, the match counts in the standings but the queue/bracket does not advance; re-entering the score records the match twice.
- Two phones editing the queue at once: each PUTs the document it computed from its own copy, so the later write silently drops the earlier one ("last write wins"). [VERIFY: backend/server.js:648]
**Fix options:** a server endpoint that records the match and updates the document in one transaction; or optimistic concurrency (send `updated_at`, reject when stale).

### D4 🟠 Deleting a team leaves dangling ids in the queue or tournament
`deleteTeam` does not touch `app_state`. [VERIFY: backend/server.js:527-543] The queue keeps the id, shown as `…` because `teamById` returns `undefined` [VERIFY: frontend/src/components/beerpong/common.js:43]. If that team is at the table, saving a score fails with "Een van de teams bestaat niet meer" [VERIFY: backend/server.js:628-630] until someone removes it from the queue by hand. A bracket containing it cannot be completed.
**Fix:** in the same transaction, filter the id out of `queue.order`, and either refuse to delete a team that is in an active tournament or mark it as a walkover.

### D5 🟡 `POST /api/spins` does not validate the wheel
`wheel_id` and `item` are only checked for truthiness. [VERIFY: backend/server.js:267-270] With FK enforcement on (see 01 §1), an unknown `wheel_id` fails the FK and returns **500** with the raw SQLite message instead of 404. `item` is not checked against the wheel's items, so the leaderboard can be filled with arbitrary labels through the API.

### D6 🟡 Unprotected destructive updates
See Q6. If the PIN is meant to stop more than accidents, `PUT /api/wheels/:id` with an empty list and `PUT /api/state/*` with `null` need the same gate. CORS is open to every origin unless `CORS_ORIGIN` is set. [VERIFY: backend/server.js:114-115]

### D7 🟡 Weight limit differs between UI and API
UI maximum ×5, server maximum 10. [VERIFY: frontend/src/components/ItemList.js:3] [VERIFY: backend/server.js:209] Not a bug, but a wheel saved through the API with weight 6-10 resets to 1 on its next tap in the UI (`weight >= MAX_WEIGHT ? 1 : weight + 1`). [VERIFY: frontend/src/components/ItemList.js:46]

### D8 🟡 Elimination mode and duplicate labels
Removal is by label, so two identical items leave the wheel together after one win. [VERIFY: frontend/src/components/WheelPage.js:60] [VERIFY: frontend/src/components/WheelPage.js:310]

### D9 🟡 Pending wheel delete on unmount can fail silently
When the page unmounts inside the 6 s undo window, the delete is sent with `.catch(() => {})`. [VERIFY: frontend/src/components/WheelPage.js:120-130] If that request fails (e.g. the stored PIN went stale), the wheel was hidden but never deleted and reappears on the next load, with no message.

### D10 🟡 Stale comment in `.gitignore`
The comment says `wheels.db` "is still tracked from earlier commits" [VERIFY: .gitignore:10-12], but `git ls-files backend` lists only `check_db.js`, `package.json`, `server.js` and `test/api.test.js`: it is no longer tracked. Also note `CLAUDE.md` is ignored here. [VERIFY: .gitignore:2]

### D11 🟡 Runtime images on an end-of-life Node
Both images use `node:18-alpine`. [VERIFY: Dockerfile.backend:1] [VERIFY: Dockerfile.frontend:1] [VERIFY: Dockerfile.frontend:13] Node 18 reached end of life in April 2025; move to an active LTS (then rebuild `better-sqlite3`).

### D12 🟡 `check_db.js` ignores `DB_PATH`
It always opens `backend/wheels.db`. [VERIFY: backend/check_db.js:3] With a custom `DB_PATH` it inspects (or creates) the wrong file.

### D13 🟡 Double replay per beerpong refresh
`/api/players` and `/api/teams` each run `computeStats()`, so one refresh replays all matches twice. [VERIFY: backend/server.js:382] [VERIFY: backend/server.js:486] [VERIFY: frontend/src/components/BeerpongScoreboard.js:30-31] Fine at current scale; a combined `/api/stats` endpoint would halve the work.

## Part C: Pitfalls for contributors

| Pitfall | Why | Evidence |
|---------|-----|----------|
| Changing an API shape and only fixing the backend | the component tests run against `testServer.js`, a hand-written copy of the API | [VERIFY: frontend/src/testServer.js:1-3] |
| Parsing DB timestamps with `new Date(x)` | SQLite gives UTC without a zone; use `parseDbDate` | [VERIFY: frontend/src/utils.js:4-6] |
| Adding a column to `CREATE TABLE` only | existing DBs need an `addColumn(...)` line too | [VERIFY: backend/server.js:84-91] |
| Passing a fresh `onSpinningChange` function each render | the wheel's cleanup effect cancels the running spin | 03 §8 · [VERIFY: frontend/src/components/SpinWheel.js:249-254] |
| Writing `players.wins` / `teams.wins` | unused; stats are derived | [VERIFY: backend/server.js:304-305] |
| Expecting `REACT_APP_API_URL` to work on a public host | it is ignored unless the page host is localhost | [VERIFY: frontend/src/api.js:5-10] |

## Verification checklist

- [x] D1 confirmed against `git ls-files` (no `Dockerfile`).
- [x] D2 confirmed: `grep "app.set\|trust proxy\|X-Forwarded"` over `server.js` and `nginx.conf` finds nothing.
- [x] D10 confirmed against `git ls-files backend`.
- [x] No defect is stated without a cited line.
