# Curling Clash 🥌

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/Ananpng123/curling-clash/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/Ananpng123/curling-clash/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)


A complete, self-contained browser curling game in a single `index.html`.
No external dependencies, images, fonts, accounts, or build step — open the
file in any modern browser (or serve the folder) and play. Touch works too.

Built for the make.fun free contest **“Make the best curling game”**
(deadline 2027-01-05 05:25 HKT, $100 prize pool).

## How to play

- **Aim & throw:** drag from the stone with mouse or finger. Drag direction
  sets the line, drag length sets power (watch the power meter). The dotted
  line previews the slide, including curl, and shows where the stone would
  stop or first make contact. Release to throw.
- **Curl:** choose *Curl left / Straight / Curl right* before throwing
  (keys `A` / `S` / `D` or arrow keys). Spinning stones bend sideways, and
  bend more as they slow down — like real ice.
- **Sweep:** hold the **SWEEP** button (or `Space`) while your stone slides.
  Sweeping cuts friction and straightens the line, carrying the stone farther.
- **Modes:** *vs Computer* (you are Red, AI plays Blue) or *2 players* on the
  same device. **New match** restarts at any time.

## Rules implemented

- 3 ends, 6 stones per team per end, teams alternate throws.
- The hammer (last stone) starts with Blue and passes to the team that did
  not score, as in real curling.
- **Scoring:** only stones in (or touching) the house count. The team with
  the stone closest to the button scores 1 point for each of its stones that
  is closer than the opponent's best stone. No stones in the house = blank end.
- Stones that stop before the hog line without touching anything are removed
  (hog-line violation). Stones crossing a sideline or the back line are out.
- Takeouts, guards, draws and freezes all emerge from the physics.

## The AI opponent

Blue reads the position each turn: if Red holds shot stone it usually plays
a takeout at hitting weight; if Blue holds shot it guards/draws in front;
otherwise it draws to the button. It picks a curl, compensates its aim for
the expected bend, and adds small human-like errors in line and weight, so
games stay competitive but winnable.

## Technical notes

- Fixed-timestep physics (240 Hz substeps) decoupled from rendering, so
  behaviour is identical on 60 Hz and 120 Hz displays.
- Constant-deceleration ice friction with a clean stop (no jitter);
  sweeping lowers the friction coefficient and damps curl.
- Curl is a lateral acceleration that grows as the stone slows.
- Equal-mass elastic collisions (restitution 0.93) with positional
  relaxation passes — stones cannot tunnel through or overlap each other,
  even in a crowded house at full takeout weight.
- The trajectory preview runs the same physics core on a ghost stone.
- All artwork is drawn on canvas at runtime (pebbled ice, house rings,
  granite stones with rotating handles, shadows and highlights).

## Self-test

```
node test-physics.js
```

Extracts the physics core from `index.html` and checks 21 cases: draw weight
stopping on the button, sweeping distance, curl direction/drift, momentum
transfer, no-overlap in clusters, out-of-bounds removal, five scoring
scenarios, and a full simulated 3-end AI match. All passing at submission
time. The page was also syntax-checked and served locally (HTTP 200).

## Submission note (make.fun)

Submitting on make.fun requires an account. **Nothing has been registered or
submitted yet — pending lei's confirmation.** Once confirmed, submit
`index.html` as the entry (single-file, self-contained) before
2027-01-05 05:25 HKT.
