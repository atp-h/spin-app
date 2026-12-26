# 01 · Data Structures (数据结构详解)

Commit `4468d20`. Four layers: SQLite schema, API payloads, shared JSON documents, client-side state.

## 1. SQLite schema

Created with `CREATE TABLE IF NOT EXISTS` at every start. [VERIFY: backend/server.js:17-82]

```
 wheels 1───* spins                 sessions 1───* matches
  id PK          id PK               id PK             id PK
  name           wheel_id FK→wheels  name              team_a_id FK→teams
  items (JSON)   item (text)         started_at        team_b_id FK→teams
  created_at     created_at                            score_a, score_b
                 ON DELETE CASCADE                     winner_id FK→teams
                                                       session_id (no FK, added by migration)
 players *───* teams  via team_players                 created_at
  id PK            id PK          team_id  FK CASCADE
  name UNIQUE      name UNIQUE    player_id FK CASCADE   app_state
  wins (legacy)    wins (legacy)  PK(team_id,player_id)   key PK ('queue'|'tournament')
  is_present       created_at                             value (JSON text)
  emoji (migr.)                                           updated_at
  updated_at
```

| Table | Notes | Evidence |
|-------|-------|----------|
| `wheels` | `items` is a JSON string, parsed on read | [VERIFY: backend/server.js:18-23] [VERIFY: backend/server.js:180-183] |
| `spins` | FK to wheels, `ON DELETE CASCADE` | [VERIFY: backend/server.js:25-31] |
| `players` | `name` UNIQUE; `wins` unused (see below) | [VERIFY: backend/server.js:33-39] |
| `teams` | `name` UNIQUE; `wins` unused | [VERIFY: backend/server.js:41-46] |
| `team_players` | composite PK, both FKs cascade | [VERIFY: backend/server.js:48-54] |
| `matches` | three FKs to teams, **no** cascade | [VERIFY: backend/server.js:56-67] |
| `sessions` | "an evening (or season)" | [VERIFY: backend/server.js:69-74] |
| `app_state` | small shared JSON documents | [VERIFY: backend/server.js:76-81] |

**Legacy columns.** The code comment states `players.wins` / `teams.wins` are unused; no statement in `server.js` writes them. [VERIFY: backend/server.js:304-305]

**Foreign keys.** Cascades and the `FOREIGN KEY constraint failed` handlers depend on FK enforcement being on. `server.js` never runs `PRAGMA foreign_keys`; it relies on the driver default. The previous analysis (at `fcf032a`) checked `better-sqlite3@9.2.2`, which compiles SQLite with `SQLITE_DEFAULT_FOREIGN_KEYS=1`. This could not be re-checked here because `node_modules` is absent. The code that depends on it: [VERIFY: backend/server.js:518-520] [VERIFY: backend/server.js:525-526] [VERIFY: backend/server.js:628-630]

### 1.1 Migrations

`addColumn(table, column, definition)` reads `PRAGMA table_info` and runs `ALTER TABLE … ADD COLUMN` only when the column is missing. [VERIFY: backend/server.js:85-88]

| Column | Evidence |
|--------|----------|
| `players.is_present INTEGER DEFAULT 1` (also in CREATE, so a no-op on new DBs) | [VERIFY: backend/server.js:89] |
| `players.emoji TEXT` | [VERIFY: backend/server.js:90] |
| `matches.session_id INTEGER` | [VERIFY: backend/server.js:91] |

Indexes on `spins.wheel_id`, `matches.winner_id`, `matches.session_id`, and both `team_players` columns. [VERIFY: backend/server.js:93-100]

**Bootstrap session.** If `sessions` is empty, one transaction inserts `'Avond 1'` with `started_at = MIN(matches.created_at)` (or now) and assigns every match without `session_id` to it. [VERIFY: backend/server.js:102-110]

**Current session** = highest `id`. [VERIFY: backend/server.js:112]

## 2. Wheel items (polymorphic)

```
item := "label"                       // weight 1
      | { label: string, weight: int } // server accepts 1..10
```

- Server validation: non-empty string, or object with a non-empty `label` and an integer `weight` in [1,10]. An empty array is valid. [VERIFY: backend/server.js:205-210]
- Client normalises to slices `{ label, weight }` (`weight || 1`). [VERIFY: frontend/src/components/SpinWheel.js:22-24]
- Client writes weight-1 items back as plain strings "to keep older data compatible". [VERIFY: frontend/src/components/WheelPage.js:30-31]
- The UI cycles weight 1→5→1 (`MAX_WEIGHT = 5`), below the server's limit of 10. [VERIFY: frontend/src/components/ItemList.js:3] [VERIFY: frontend/src/components/ItemList.js:44-47]

## 3. API payloads (derived records)

### 3.1 Stat block (players and teams)

`computeStats()` gives every player and team this block: [VERIFY: backend/server.js:321]

```
{ wins, played, tonight_wins, tonight_played, rating, streak }
  rating: Elo, starts 1000, rounded on output            [VERIFY: backend/server.js:306] [VERIFY: backend/server.js:365]
  streak: +n = n wins in a row, -n = n losses in a row   [VERIFY: backend/server.js:332-333]
  tonight_*: counts only matches whose session_id = current session  [VERIFY: backend/server.js:341]
```

- Player row = `{ id, name, emoji, is_present, updated_at, …stat block }`. [VERIFY: backend/server.js:312] [VERIFY: backend/server.js:370]
- Team row = `{ id, name, created_at, members: "A & B" | null, player_ids: [..], …stat block }`. [VERIFY: backend/server.js:371-376]
- Both lists are sorted by rating, then wins, then name. [VERIFY: backend/server.js:366]

### 3.2 Other responses

| Endpoint | Shape | Evidence |
|----------|-------|----------|
| `/api/players/:id/stats` | `{ player, partners: [{id,name,emoji,played,wins}], opponents: [...] }`; `wins` = wins **of the requested player** in those games | [VERIFY: backend/server.js:404-424] |
| `/api/matches` | match row + `team_a_name`, `team_b_name`, `winner_name` (`'Verwijderd Team'` / `'Onbekend'` fallbacks) | [VERIFY: backend/server.js:584-595] |
| `/api/sessions` | session row + `matches` count | [VERIFY: backend/server.js:551-554] |
| `/api/wheels/:id/leaderboard` | `[{ item, wins }]` | [VERIFY: backend/server.js:290-296] |
| `/api/state/:key` | `{ value: <JSON or null> }` | [VERIFY: backend/server.js:655] |
| error | `{ error }`, PIN errors add `pin_required: true` | [VERIFY: backend/server.js:149] [VERIFY: backend/server.js:160] |

## 4. Shared JSON documents (`app_state`)

Only the keys `queue` and `tournament` are accepted (otherwise 404). [VERIFY: backend/server.js:649] [VERIFY: backend/server.js:652]

### 4.1 Winner-stays-on queue

```
queue = { order: [teamId, ...], streak: number }
          order[0], order[1] = at the table; order[0] is the holder
```
[VERIFY: frontend/src/components/beerpong/logic.js:37-40]

### 4.2 Tournament bracket

```
bracket = { rounds: [ [ match, ... ], ... ], champion: teamId | null }
match   = { a, b, winner, score_a, score_b, match_id }
a / b   = teamId | null (not decided) | BYE (-1)
```
[VERIFY: frontend/src/components/beerpong/logic.js:50-53]

`match_id` links a bracket slot to the stored `matches` row. [VERIFY: frontend/src/components/beerpong/logic.js:96-104]

## 5. Client state

### 5.1 App-wide (`AppContext`)

`{ notify, withPin, ensurePin, version, soundOn }`, memoised in `App`. [VERIFY: frontend/src/App.js:81-84]
The default context value has no `ensurePin`. [VERIFY: frontend/src/hooks.js:50-55]

Toast = `{ id, message, type: 'error'|'success'|'info', action?: { label, onClick } }`. [VERIFY: frontend/src/App.js:38-43]

### 5.2 `WheelPage`

| State | Meaning | Evidence |
|-------|---------|----------|
| `wheels`, `currentId` | list and selection; `currentId` starts from `localStorage['spin-last-wheel']` | [VERIFY: frontend/src/components/WheelPage.js:37-39] |
| `elimination` | `{ [wheelId]: { on, removed: [label] } }`, device-only, in `localStorage['spin-elimination']` | [VERIFY: frontend/src/components/WheelPage.js:51-52] [VERIFY: frontend/src/components/WheelPage.js:110] |
| `activeSlices` | slices minus removed labels when elimination is on | [VERIFY: frontend/src/components/WheelPage.js:59-62] |
| `pendingDelete` ref | `{ wheel, timer }` during the 6 s undo window | [VERIFY: frontend/src/components/WheelPage.js:10] [VERIFY: frontend/src/components/WheelPage.js:245] |
| `selectedResult` | `{ label, color, wheelId, eliminate }` | [VERIFY: frontend/src/components/WheelPage.js:297] |

### 5.3 `SpinWheel`

`rotation` (degrees, unbounded and only ever growing), `rotationRef` (rotation at the end of the last spin), `winnerIndex`, `isSpinning`, `frameRef` (current rAF id or `null`). [VERIFY: frontend/src/components/SpinWheel.js:219-231]

### 5.4 `BeerpongScoreboard`

One `data` object `{ players, teams, matches, sessions, queue, tournament }` loaded by six parallel GETs and spread into every sub-tab with `refresh`, `ensureTeam`, `recordMatch` and `saveState`. [VERIFY: frontend/src/components/BeerpongScoreboard.js:18] [VERIFY: frontend/src/components/BeerpongScoreboard.js:27-44] [VERIFY: frontend/src/components/BeerpongScoreboard.js:97-100]

### 5.5 `localStorage` keys

| Key | Owner | Evidence |
|-----|-------|----------|
| `spin-sound` | App | [VERIFY: frontend/src/App.js:13] |
| `spin-pin` | api.js | [VERIFY: frontend/src/api.js:14] |
| `spin-last-wheel`, `spin-elimination` | WheelPage | [VERIFY: frontend/src/components/WheelPage.js:11-12] |

## Verification checklist

- [x] Schema copied from the `CREATE TABLE` text, not from docs.
- [x] Every payload field traced to the `res.json(...)` that emits it.
- [x] Queue and bracket shapes taken from the comments and constructors in `logic.js`.
