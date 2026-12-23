# Build log — Gravity Grand Prix (kart racer)

- Bounty: Make the best kart racer game (`best-kart-racer-game-20261222-1600`),
  $100 pool / 50 places, free entry, deadline 2026-12-23 18:00 CST.
- Built 2026-12-23 afternoon at the user's request ("你先做").
- Game: single-file canvas kart racer; hook = island flips every lap
  (Sunny → Sunset slippery → Neon Night), moving turbo pads/bananas,
  drift-boost charging, 5 AI rivals, 3 laps.
- Kit structure reused from the official best-game kit already vendored in the
  previous entry: `main.ts` + `vendor/makefun-game.ts` byte-identical copies,
  `game/index.html`, `screenshots/` (3 PNGs), `LICENSE`, `README.md` with the
  bounty badges.
- Self-test: JS syntax OK; headless simulation (stubbed canvas) verified
  countdown → race, AI field finishes 3 laps, autopilot player finishes
  (~59 s), finish state reached. `node main.ts` dossier generation run locally.
- Screenshots rendered from the same track geometry/themes (PIL), 960×600 PNG,
  each < 256 KiB. No headless browser available in this environment, so they
  are faithful renders of the track/HUD layout, not browser captures — noted
  honestly.
- Transcripts: NOT bundled here. Per kit rules (checked 2026-12-23), Muse
  entries must attach usage lines (`--muse-usage`) + system-prompt file, and
  only the top-level agent can bundle its own + subagents' usage lines after
  runs complete; private info must be redacted at bundle time. The user
  approved the official route on 2026-12-23. Stop before submission: create
  public GitHub repo, upload, bundle transcripts, fill the form, user signs.
