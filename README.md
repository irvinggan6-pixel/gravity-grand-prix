# gravity-grand-prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/irvinggan6-pixel/gravity-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/irvinggan6-pixel/gravity-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Gravity Grand Prix: a top-down kart racer on an island that flips every lap —
Sunny (full grip) → Sunset (slippery) → Neon Night (turbo pads). Drift corners
to charge a boost, grab ⚡ pads, dodge 🍌 bananas, beat 5 AI rivals over 3 laps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# then open game/index.html in a desktop browser (offline, no dependencies)
```

## How to play

- **WASD / Arrow keys** — drive. **Space** — hold in corners to charge a drift
  boost, release to fire it. **R** — reset to track. Touch buttons on mobile.
- Off-road grass is slow; the racing line wins. Turbo pads and bananas move
  every lap, and grip drops on the sunset lap, so lap 2 is where races flip.
- HUD shows position, lap, race time, last lap and speed; finish screen shows
  total + per-lap times.

## Design notes

- One self-contained `game/index.html` (~15 KB), canvas 2D, no assets/network.
- Track is a Catmull-Rom spline; progress/laps from nearest-centreline index,
  AI karts chase look-ahead points with lateral offsets and mild rubber-banding.
- Verified headlessly: JS syntax check, countdown→race transition, AI field
  completes 3 laps, autopilot player finishes the race (~59 s).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
