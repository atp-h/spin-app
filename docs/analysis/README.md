# Spin-App Codebase Analysis

Code-grounded technical documentation of `spin-app` at commit **`4468d20`** (2026-10-29). This replaces the earlier analysis of `fcf032a`. Every claim carries a `[VERIFY: file:line]` or `[VERIFY: file:start-end]` tag pointing at the code that backs it. Paths are relative to the repository root. If the code changes, line numbers drift: re-run the check script below.

## Documents

| # | Document | Contents |
|---|----------|----------|
| 00 | [SYSTEM_OVERVIEW](00-SYSTEM_OVERVIEW.md) | Topology, module map, full API table, config, tests |
| 01 | [DATA_STRUCTURES](01-DATA_STRUCTURES.md) | SQLite schema and migrations, payloads, queue/bracket JSON, client state |
| 02 | [DATA_FLOW](02-DATA_FLOW.md) | Live sync, spin, wheel edit/undo-delete, PIN gate, beerpong flows, service worker |
| 03 | [ALGORITHM-SpinWheel](03-ALGORITHM-SpinWheel.md) | Weighted pick, landing math (§3, referenced from `SpinWheel.js:35`), easing, rendering |
| 04 | [ALGORITHM-Beerpong](04-ALGORITHM-Beerpong.md) | Derived stats, team and duo Elo, streaks, Fisher–Yates, winner-stays-on, bracket |
| 05 | [KEY_FUNCTIONS](05-KEY_FUNCTIONS.md) | Line-by-line: PIN check, version bump, teams, deleteTeam, backups, withPin, … |
| 06 | [KEY_QUESTIONS](06-KEY_QUESTIONS.md) | Why/how Q&A, **13 defects/risks (D1-D13)**, contributor pitfalls |

## Module inventory (Phase 1.5)

App code only (tests, `testServer.js`, `setupTests.js` and the 2,510-line `App.css` excluded): **3,547 lines**.

| Module | File(s) | Lines | Complexity | Covered in |
|--------|---------|------:|-----------|------------|
| Backend API, schema, Elo, backups | `backend/server.js` | 708 | High | 00, 01, 02, 04, 05, 06 |
| DB inspector | `backend/check_db.js` | 10 | Trivial | 06 D12 |
| Wheel renderer + spin math + audio | `components/SpinWheel.js` | 379 | High (math) | 03, 05 |
| Wheel page (CRUD, undo, elimination, party) | `components/WheelPage.js` | 517 | Medium-High | 01, 02, 03, 05 |
| Item editor | `components/ItemList.js` | 164 | Low | 01, 06 |
| Spin scoreboard | `components/Scoreboard.js` | 52 | Trivial | 02 |
| App shell, toasts, PIN gate | `App.js`, `PinPrompt.js`, `Toasts.js`, `Modal.js` | 262 | Medium | 01, 02, 05 |
| HTTP + live sync + utils | `api.js`, `hooks.js`, `utils.js` | 105 | Medium | 02, 05 |
| Beerpong container | `components/BeerpongScoreboard.js` | 129 | Medium | 01, 02, 05 |
| Beerpong pure logic | `components/beerpong/logic.js` | 112 | Medium (algorithms) | 04 |
| Play modes | `components/beerpong/PlayTab.js` | 357 | Medium-High | 02, 04 |
| Team draw | `components/beerpong/TeamDraw.js` | 88 | Medium | 03, 05 |
| Standings / players / history / shared UI | `StandingsTab.js`, `PlayersTab.js`, `HistoryTab.js`, `common.js` | 507 | Low-Medium | 02, 04 |
| PWA | `public/service-worker.js`, `manifest.json`, `index.js` | 69 + json | Low | 02 |
| Static help, confetti | `Manual.js`, `Confetti.js` | 88 | Trivial | 00 |
| Deployment / CI | compose, 2 Dockerfiles, `nginx.conf`, workflow | ~90 | Low | 00, 06 |

**Scope note.** The skill template asks for 1,500-3,000 lines per algorithm document and more than 10,000 lines in total. That is more than three times the size of the code. The documents are sized to the code instead, because padding them would mean inventing content, which the no-hallucination rule forbids.

## Verification report (Phase 7)

**Reference check.** A script extracted every `[VERIFY: …]` tag from these 8 files and checked that each file exists and each line or range is within the file. Results are in the summary at the bottom of this section. Selected tags were also read back against the cited lines (e.g. the `.gitignore` and `docker-compose.yml` ranges were corrected during this pass).

**Empirical checks** (Node 24, functions extracted verbatim from the source, not re-implemented):
- **Spin landing:** 200,000 simulated spins (1-30 slices, weights 1-10, random start, normal and reduced-motion durations) gave **0** landings outside the chosen slice. Total rotation was in [2, 13) turns.
- **Weighted pick:** weights 1:2:5 over 800k draws gave 0.1255 / 0.2495 / 0.6250.
- **Slice colours:** no adjacent equal colours for n = 2…60, seam included.
- **Shuffle:** Fisher–Yates gives all 24 orders of 4 within ±2.3% of uniform. The old `sort(random)` approach ranged from 3,655 to 44,818 per order.
- **Bracket:** shapes for 2-9 teams; never BYE vs BYE; 5 teams finish after 4 results.
- **Elo:** worked numbers in 04 §3.3 come from executing `server.js:306-309`.

**Not verified at runtime:**
- The test suites were not run, because no `node_modules` are installed (backend: `npm install && npm test`; frontend: `npm install && CI=true npm test`).
- better-sqlite3's FK default was not re-checked (see 01 §1).

**Reference check summary:** 402 tags across 7 documents; 0 missing files, 0 out-of-range lines. All 111 distinct single-line tags were printed next to their code and read back by hand.
