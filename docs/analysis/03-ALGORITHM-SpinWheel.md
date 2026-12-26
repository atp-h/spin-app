# 03 · Algorithm: Spin Wheel (转盘算法)

Commit `4468d20`. Source: `frontend/src/components/SpinWheel.js`. `SpinWheel.js:35` points to **§3** of this document for the landing math.

## 1. Overview

```
items ─toSlices─▶ slices{label,weight} ─sliceBounds─▶ bounds[0..360]
                                 │
spin(): winner = pickWeighted(slices)          ← outcome decided first
        endAngle = 360 − centre(winner)        ← where it must stop
        duration ∈ [min,max), spins = f(duration)
        target = start + spins·360 + Δ
        rAF: rotation = start + (target−start)·easeOutCubic(t)
             tick on each slice change; at t=1 report winner
```
The animation only shows a result that has already been chosen. [VERIFY: frontend/src/components/SpinWheel.js:288-301]

## 2. Geometry

### 2.1 Slices and bounds

Each slice's angle is proportional to its weight:

```
W = Σ wᵢ ;  bounds[0] = 0 ;  bounds[i+1] = bounds[i] + 360·wᵢ/W ;  bounds[n] := 360
```
[VERIFY: frontend/src/components/SpinWheel.js:26-33]
Setting the last bound to exactly 360 removes floating-point drift at the seam. [VERIFY: frontend/src/components/SpinWheel.js:31]

### 2.2 Drawing convention

Slice `i` is drawn from `bounds[i] − 90°` to `bounds[i+1] − 90°` in canvas angles. Canvas angle 0 points right (3 o'clock), so −90° is 12 o'clock: slice 0 starts at the top and slices go clockwise. [VERIFY: frontend/src/components/SpinWheel.js:146-151]
The whole slice layer is rotated by `rotation` degrees, and canvas rotation is clockwise. [VERIFY: frontend/src/components/SpinWheel.js:144]
The pointer is a fixed DOM element at the top. The rim and bulbs are drawn before the rotation, so they stay still. [VERIFY: frontend/src/components/SpinWheel.js:105-125] [VERIFY: frontend/src/components/SpinWheel.js:360]

## 3. Landing math (which slice is under the pointer)

After a clockwise rotation `R`, the point under the top pointer is the point that was at wheel angle `−R` before rotating. So:

```
θ = (−R mod 360 + 360) mod 360      (normalised to [0,360))
slice(R) = the i with bounds[i] ≤ θ < bounds[i+1]
```
`sliceAt` implements exactly this; passing a number instead of bounds means equal slices. [VERIFY: frontend/src/components/SpinWheel.js:35-44]

**Choosing the stop angle.** To put the centre `cᵥ = (bounds[v] + bounds[v+1]) / 2` of winner `v` under the pointer we need `−R ≡ cᵥ (mod 360)`, i.e.

```
endAngle = (360 − cᵥ) mod 360
```
[VERIFY: frontend/src/components/SpinWheel.js:291-292]

**Reaching it from the current rotation** `S` (always forward):

```
Δ      = (endAngle − (S mod 360) + 360) mod 360        ∈ [0, 360)
target = S + spins·360 + Δ          ⇒ target ≡ endAngle (mod 360)
```
[VERIFY: frontend/src/components/SpinWheel.js:301]

Check: `target mod 360 = (S mod 360 + Δ) mod 360 = endAngle`, so `θ(target) = cᵥ`, which lies strictly inside slice `v` because every weight ≥ 1. ∎

**Empirical check (this analysis).** Lines 3-6 and 17-53 of `SpinWheel.js` were extracted verbatim and run in Node 24. The test replayed lines 284-301 plus the final frame (`eased = 1`) for 100,000 random wheels (1-30 slices, weights 1-10, random start rotation), each at a random normal duration and at the reduced 1,500 ms. Result: **0 of 200,000** landings off the chosen slice. Total rotation ranged over [2, 13) turns.

The repo's own unit test covers the same property. [VERIFY: frontend/src/__tests__/SpinWheel.test.js:25-37]

## 4. Weighted winner selection

```
r ~ U[0, W);  for i: r −= wᵢ; if r < 0 return i
P(i) = wᵢ / W
```
[VERIFY: frontend/src/components/SpinWheel.js:46-53]
The final `return slices.length − 1` only catches floating-point edge cases.

Empirical: weights 1:2:5 over 800,000 draws gave 0.1255 / 0.2495 / 0.6250 (expected 0.125 / 0.25 / 0.625).

Slice area is proportional to weight too (§2.1), so the visual share matches the chance of winning. The tooltip in the editor shows `round(w/W·100)%`. [VERIFY: frontend/src/components/ItemList.js:136]

## 5. Duration, turns and easing

| Quantity | Formula | Evidence |
|----------|---------|----------|
| Duration (normal) | `min + U·(max−min)`; default 4000-9000 ms | [VERIFY: frontend/src/components/SpinWheel.js:8-10] [VERIFY: frontend/src/components/SpinWheel.js:296-299] |
| Duration (reduced motion) | `min(1500, min)` | [VERIFY: frontend/src/components/SpinWheel.js:11] [VERIFY: frontend/src/components/SpinWheel.js:297-298] |
| Full turns | `round(1.2·seconds) + {0 or 1}` | [VERIFY: frontend/src/components/SpinWheel.js:300] |
| Easing | `eased = 1 − (1 − t)³` | [VERIFY: frontend/src/components/SpinWheel.js:308-311] |

Turns per duration (default range): `round(4.8 … 10.8) = 5 … 11`, plus 0 or 1 → **5-12 full turns** plus Δ < 1 turn. With reduced motion: `round(1.8) = 2`, plus 0 or 1 → 2-3 turns.
Turns grow with duration, so "a long spin is not just a slow one". [VERIFY: frontend/src/components/SpinWheel.js:294-295]

The team draw passes `durationRange = [1800, 2800]` for quicker spins. [VERIFY: frontend/src/components/beerpong/TeamDraw.js:7] [VERIFY: frontend/src/components/beerpong/TeamDraw.js:67]

**Speed profile.** `d(eased)/dt = 3(1−t)²`: the wheel starts at 3× the average angular speed and slows smoothly to 0 at `t = 1`.

## 6. Ticks and sound

- Each frame computes `sliceAt(current)`. On a change, if at least `TICK_MIN_GAP = 35` ms have passed since the last tick, the pointer gets a CSS "flick" and a 1400 Hz tick plays. [VERIFY: frontend/src/components/SpinWheel.js:13] [VERIFY: frontend/src/components/SpinWheel.js:315-321]
- At full speed several slice changes can fall inside 35 ms. `lastSlice` is only updated when a tick fires, so those crossings collapse into a single tick once the gap allows. The rate is capped at ~28 ticks/s and there is not one tick per slice. [VERIFY: frontend/src/components/SpinWheel.js:316-318]
- Audio: one shared lazily created `AudioContext`, made on the first spin (a user gesture) and resumed if suspended. The win sound is a C-major arpeggio (523.25, 659.25, 783.99, 1046.5 Hz). [VERIFY: frontend/src/components/SpinWheel.js:58-88]
- The `soundOn` prop goes through a ref, so toggling sound mid-spin takes effect at once without restarting the animation. [VERIFY: frontend/src/components/SpinWheel.js:230-231]

## 7. Rendering

| Feature | Detail | Evidence |
|---------|--------|----------|
| HiDPI | canvas buffer `size·dpr`, CSS size `size`, `ctx.scale(dpr)` | [VERIFY: frontend/src/components/SpinWheel.js:256-267] |
| Seam colour | with 12 colours, if the last slice would repeat colour 0 it uses `COLORS[6]` | [VERIFY: frontend/src/components/SpinWheel.js:16-20] |
| Label size | `max(10, min(size·0.05, radius·0.6·sliceRad·0.55, 20))` | [VERIFY: frontend/src/components/SpinWheel.js:153-154] |
| Label truncation | drop characters until `text…` fits `0.62·radius` | [VERIFY: frontend/src/components/SpinWheel.js:90-95] [VERIFY: frontend/src/components/SpinWheel.js:147] |
| Winner highlight | dim the other slices, white outline on the winner | [VERIFY: frontend/src/components/SpinWheel.js:163-166] [VERIFY: frontend/src/components/SpinWheel.js:195-203] |
| Chasing lights | 20 bulbs, alternate every 90 ms while spinning | [VERIFY: frontend/src/components/SpinWheel.js:12] [VERIFY: frontend/src/components/SpinWheel.js:114-124] |
| Font load | redraw after `document.fonts.ready` | [VERIFY: frontend/src/components/SpinWheel.js:239-242] |
| Size | `w−48` (≤480 px), `min(w−60, 360)` (≤768 px), else 420; party mode passes its own size | [VERIFY: frontend/src/components/SpinWheel.js:208-214] [VERIFY: frontend/src/components/WheelPage.js:33] |

Empirical (this analysis): for n = 2…60 slices, no two neighbouring slices (seam included) share a colour.

## 8. Lifecycle safety

| Case | Handling | Evidence |
|------|----------|----------|
| Item list changes | clear the winner highlight | [VERIFY: frontend/src/components/SpinWheel.js:244-245] |
| Unmount mid-spin | cancel rAF, report `spinning=false`, never call `onSpinEnd` | [VERIFY: frontend/src/components/SpinWheel.js:247-254] |
| Switching wheels | `key={currentId}` remounts the wheel | [VERIFY: frontend/src/components/WheelPage.js:339] |
| Double click | `spin` returns early while spinning or empty | [VERIFY: frontend/src/components/SpinWheel.js:278] |
| External trigger | `useImperativeHandle` exposes `spin()` ("Spin again", team draw) | [VERIFY: frontend/src/components/SpinWheel.js:339] [VERIFY: frontend/src/components/WheelPage.js:323-327] |

The unmount effect depends on `[onSpinningChange]`. If a parent passes a new function identity during a spin, React runs that cleanup and the spin is cancelled. Both current callers keep it stable: WheelPage uses `useCallback` over App's state setter, and TeamDraw passes nothing. [VERIFY: frontend/src/components/WheelPage.js:132-135] [VERIFY: frontend/src/App.js:138] [VERIFY: frontend/src/components/beerpong/TeamDraw.js:61-68]

## 9. Complexity

- Per frame: `sliceAt` is a linear scan, O(n); drawing is O(n) arcs and labels, and `fitText` is O(L) measureText calls per label.
- `setRotation` every frame re-renders the component; the draw effect runs once per frame. For the ≤ ~30-item wheels the UI targets this is negligible.

## 10. Elimination mode ("Afvalrace") and team draw

- Elimination filters labels out of the slices passed to `SpinWheel`. A winner is added to `removed` when its result modal closes; "Spin again" waits one frame so the shrunken wheel is in place before spinning. [VERIFY: frontend/src/components/WheelPage.js:59-62] [VERIFY: frontend/src/components/WheelPage.js:306-327]
- Removal is by **label**, so duplicate labels leave together. [VERIFY: frontend/src/components/WheelPage.js:60]
- Team draw: four sequential spins over the remaining present players, `PAUSE_BETWEEN_SPINS = 700` ms. Drawn 1-2 → side A, 3-4 → side B. [VERIFY: frontend/src/components/beerpong/TeamDraw.js:7-47]

## Verification checklist

- [x] §3 derivation matches lines 39, 292 and 301 symbol for symbol.
- [x] Turn-count range derived from line 300 and confirmed empirically.
- [x] Weighted-pick distribution confirmed empirically.
