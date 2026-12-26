# 04 · Algorithm: Beerpong League (啤酒乒乓算法)

Commit `4468d20`. Server: `backend/server.js:303-428`. Client: `frontend/src/components/beerpong/logic.js` and `PlayTab.js`.

## 1. Design: everything derived from `matches`

```
matches (chronological) ──replay──▶ per team & per player:
                                     played, wins, tonight_*, rating (Elo), streak
```
"Everything is derived from the matches table on read, so it can never drift from the match history." [VERIFY: backend/server.js:303-305]
Consequences:
- Deleting or inserting any match recomputes every rating that depends on it, with no repair step.
- Cost is O(M + P + T + L) per call (matches, players, teams, links), paid on every `GET /api/players` and `GET /api/teams`. [VERIFY: backend/server.js:380-386] [VERIFY: backend/server.js:484-490]

## 2. `computeStats()` step by step

| Step | Code | Evidence |
|------|------|----------|
| 1 | load players, teams, links, matches `ORDER BY created_at, id`, current session | [VERIFY: backend/server.js:312-316] |
| 2 | `membersOf: teamId → [playerId]` | [VERIFY: backend/server.js:318-319] |
| 3 | a fresh stat block for every player and team, `rating = 1000` | [VERIFY: backend/server.js:321-323] |
| 4 | for each match: skip it if either team no longer exists | [VERIFY: backend/server.js:336-339] |
| 5 | team Elo update + `record()` | [VERIFY: backend/server.js:343-349] |
| 6 | player Elo update over the current members of both teams | [VERIFY: backend/server.js:351-362] |
| 7 | round ratings, sort by rating → wins → name, attach `members` / `player_ids` | [VERIFY: backend/server.js:365-377] |

Step 4 is defensive only: deleting a team also deletes its matches (§6). [VERIFY: backend/server.js:525-533]

## 3. Elo rating

### 3.1 Formulas

```
E_A = 1 / (1 + 10^((R_B − R_A)/400))                   expected score of A
Δ   = K · (S_A − E_A),   K = 32,  S_A ∈ {0,1}
R_A ← R_A + Δ ;  R_B ← R_B − Δ                          zero-sum
```
[VERIFY: backend/server.js:306-309] [VERIFY: backend/server.js:344-347]

Since `E_B = 1 − E_A` and `S_B = 1 − S_A`, `K(S_B − E_B) = −Δ`, so updating B with `−Δ` is the standard symmetric Elo update.

### 3.2 Player Elo for duos

```
R̄_A = mean(rating of A's current members) ,  R̄_B likewise
E   = expectedScore(R̄_A, R̄_B)
δ   = K · (S_A − E)
every member of A: += δ ;  every member of B: −= δ
```
"A duo plays at its members' average rating, both members move by the same amount." [VERIFY: backend/server.js:351-360]
- Rating updates only when both sides have at least one existing player. W/L/streak bookkeeping (`record`) still runs for any member who does exist. [VERIFY: backend/server.js:354] [VERIFY: backend/server.js:361-362]
- With equal side sizes (2 vs 2 in every UI flow) the total of all player ratings is preserved. With unequal sizes it is not (`|A|·δ ≠ |B|·δ`). The API accepts any non-empty `player_ids` list. [VERIFY: backend/server.js:496]

### 3.3 Worked numbers (checked by running lines 306-309)

| Match | E_A | Δ | R_A | R_B |
|-------|-----|---|-----|-----|
| start | — | — | 1000 | 1000 |
| A wins | 0.5000 | 16.000 | 1016.00 | 984.00 |
| A wins | 0.5459 | 14.530 | 1030.53 | 969.47 |
| A wins | 0.5870 | 13.217 | 1043.75 | 956.25 |

Upset example: a 1000-rated side beating a 1200-rated side gains 24.31; a favourite win would have gained only 7.69 (E = 0.7597).

Output is `Math.round`ed; the replay keeps full precision internally. [VERIFY: backend/server.js:365]

### 3.4 Order dependence

Elo depends on order. The replay orders by `created_at, id`. `created_at` is SQLite `CURRENT_TIMESTAMP` with one-second resolution, so `id` breaks ties between matches in the same second. [VERIFY: backend/server.js:63] [VERIFY: backend/server.js:315]

### 3.5 Membership is read now, not at match time

Player attribution uses today's `team_players` links. `POST /api/teams` always deletes and re-inserts the links of an existing team name. [VERIFY: backend/server.js:492-511] So:
- A deleted and re-added player (new id, same name) gets back the old team's whole history. This is intended: "a player who was deleted and re-added gets their team back". [VERIFY: backend/server.js:492-493]
- Re-linking a team name to different players (only possible through a direct API call, because the UI derives the name from the member names) would move past results to the new members.

## 4. Streaks and "tonight"

```
won  : streak = max(streak, 0) + 1
lost : streak = min(streak, 0) − 1
```
[VERIFY: backend/server.js:325-334]
`tonight` is true when `m.session_id === currentSession().id`. [VERIFY: backend/server.js:341]

Client use:
- 🔥 / 🥶 badges at |streak| ≥ 3. [VERIFY: frontend/src/components/beerpong/StandingsTab.js:12-16]
- "On fire" card at streak ≥ 2. [VERIFY: frontend/src/components/beerpong/StandingsTab.js:110-114]
- "Tonight" standings sort by tonight wins → tonight win% → rating. "All time" sorts by rating → wins. [VERIFY: frontend/src/components/beerpong/StandingsTab.js:72-80]
- Best duo: ≥ 3 games, highest win% then rating. [VERIFY: frontend/src/components/beerpong/StandingsTab.js:10] [VERIFY: frontend/src/components/beerpong/StandingsTab.js:82-84]

## 5. Head-to-head (`/api/players/:id/stats`)

For each match containing the player: `mine` = the player's side, `theirs` = the other side, `won` = whether the player's side won. Every other member of `mine` is a partner and every member of `theirs` is an opponent; both are counted with `played++` and `wins += won`. [VERIFY: backend/server.js:412-421]
Sorted by games played, then wins. [VERIFY: backend/server.js:423]
Client picks the **best partner** (≥ 2 games, best win%) and the **nemesis** (most losses against). [VERIFY: frontend/src/components/beerpong/StandingsTab.js:28-33]

## 6. Team identity and deletion

- Team name = members' names sorted and joined with `" & "`, so a duo maps to one team regardless of selection order. [VERIFY: frontend/src/components/beerpong/logic.js:34-35]
- Deleting a team deletes its matches first (FK without cascade), in one transaction. [VERIFY: backend/server.js:525-543] Every rating that depended on those matches changes on the next read. The UI warns about this before deleting. [VERIFY: frontend/src/components/beerpong/StandingsTab.js:88-92]

## 7. Shuffling and pairing

Fisher–Yates: [VERIFY: frontend/src/components/beerpong/logic.js:16-24]
```
for i = n−1 … 1: j ~ U{0..i}; swap(a[i], a[j])     → every permutation has probability 1/n!
```
The previous code used `sort(() => 0.5 − Math.random())`; the comment records why that changed. Empirical, 240,000 shuffles of 4 elements in Node 24:

| Method | Distinct orders | Min count | Max count | Expected each |
|--------|-----------------|-----------|-----------|---------------|
| `shuffle` (Fisher–Yates) | 24 | 9,777 | 10,163 | 10,000 |
| `sort(random comparator)` | 24 | 3,655 | 44,818 | 10,000 |

`pairUp` = shuffle, then take consecutive pairs; with an odd count the last player is the `leftover`. [VERIFY: frontend/src/components/beerpong/logic.js:26-32]

## 8. Winner stays on

```
order = [holder, challenger, w1, w2, …]
winner = holder     → order' = [holder, w1, …, challenger] ; streak+1
winner = challenger → order' = [challenger, w1, …, holder] ; streak = 1
```
[VERIFY: frontend/src/components/beerpong/logic.js:42-48]
Empirical: `{order:[1,2,3,4], streak:2}` → winner 1 → `{order:[1,3,4,2], streak:3}`; winner 2 → `{order:[2,3,4,1], streak:1}`.

UI details:
- Free players = present players not in any queued team. [VERIFY: frontend/src/components/beerpong/PlayTab.js:139-142]
- "Loot duo's" pairs all free players at random. [VERIFY: frontend/src/components/beerpong/PlayTab.js:166-170]
- Removing index 0 resets the streak. [VERIFY: frontend/src/components/beerpong/PlayTab.js:172]
- A notification fires at streak ≥ 3. [VERIFY: frontend/src/components/beerpong/PlayTab.js:181]

## 9. Single-elimination tournament

### 9.1 Building the bracket

```
size = smallest power of two ≥ N (min 2)       byes = size − N
round 0: size/2 matches; match i = (team, BYE) for i < byes, else (team, team)
rounds 1…: size/4, size/8, …, 1 empty matches
propagate()
```
[VERIFY: frontend/src/components/beerpong/logic.js:55-75]
"The first `byes` matches get a bye, so two byes never meet." Because `byes < size/2` whenever N > size/2, no first-round match is BYE vs BYE.

### 9.2 `propagate`

One pass over the rounds in order: an undecided match with a BYE side is won by the other side. Every decided match writes its winner into slot `a` (even index) or `b` (odd index) of match `⌊i/2⌋` in the next round. `champion = final.winner`. [VERIFY: frontend/src/components/beerpong/logic.js:77-94]
One forward pass is enough because information only flows from round r to r+1, and round r is finished before round r+1 is visited.

### 9.3 Recording a result

Copy the rounds, set scores and `match_id`, `winner = scoreA > scoreB ? a : b`, then propagate again. [VERIFY: frontend/src/components/beerpong/logic.js:96-104]
The client winner rule matches the server's (`scoreA > scoreB ? teamA : teamB`), because the bracket passes `m.a, m.b` as team A/B to `recordMatch`. [VERIFY: backend/server.js:621] [VERIFY: frontend/src/components/beerpong/PlayTab.js:262-263]

### 9.4 Empirical bracket shapes (this analysis)

| Teams | Rounds | R1 matches | Byes | Round 2 seeds |
|-------|--------|-----------|------|---------------|
| 2 | 1 | 1 | 0 | — |
| 3 | 2 | 2 | 1 | `[1, null]` |
| 5 | 3 | 4 | 3 | `[1,2], [3,null]` |
| 6 | 3 | 4 | 2 | `[1,2], [null,null]` |
| 9 | 4 | 8 | 7 | `[1,2], [3,4], [5,6], [7,null]` |

A 5-team bracket where side A always wins crowned team 1 after exactly 4 recorded results (N − 1, as expected for single elimination).

Byes go to the first teams of the list. Tournament creation shuffles the team ids first, so who gets a bye is random. [VERIFY: frontend/src/components/beerpong/PlayTab.js:249-252]

### 9.5 Round names

Last round "Finale", then "Halve finale", "Kwartfinale", otherwise "Ronde k". [VERIFY: frontend/src/components/beerpong/logic.js:106-112]

## 10. Score validation (client and server agree)

| Rule | Client (`scoreProblem`) | Server |
|------|-------------------------|--------|
| empty → invalid (not 0) | [VERIFY: frontend/src/components/beerpong/logic.js:4] | [VERIFY: backend/server.js:606-607] |
| integer ≥ 0 | [VERIFY: frontend/src/components/beerpong/logic.js:9] | [VERIFY: backend/server.js:614-616] |
| no tie | [VERIFY: frontend/src/components/beerpong/logic.js:10] | [VERIFY: backend/server.js:617-619] |
| distinct teams | [VERIFY: frontend/src/components/BeerpongScoreboard.js:71] | [VERIFY: backend/server.js:611-613] |
| winner | n/a | derived, a client `winner_id` is ignored [VERIFY: backend/server.js:602] |

## Verification checklist

- [x] Elo formula matches lines 309, 345 and 357; worked numbers come from executing those lines.
- [x] Shuffle and bracket claims tested by importing an unmodified copy of `logic.js`.
- [x] Winner rule shown identical on client and server.
