# Dossier — Frostline (Aurora Curling)

**Bounty:** Make the best curling game
(make.fun/bounty/best-curling-game-20261228-2125)

**One-liner:** A complete 8-end curling match against a house-reading AI,
in one offline HTML file — real curl physics, sweeping with brooms and
brush trail, free-guard zone, hammer, and a broadcast-style HUD.

## What the screenshots show

1. `screenshots/1-slide.jpg` (`?shot=slide`) — sweeping close-up:
   brush trail behind the sliding stone, both teams' stones around
   the house, counting stone glowing gold, end/hammer/score HUD.
2. `screenshots/2-aim.jpg` (`?shot=aim`) — full-sheet aiming overview:
   house, both teams' stones, weight meter zoned GUARD/DRAW/HIT/PEEL,
   curl selector, end/hammer/score/stones-left HUD, sheet map.
3. `screenshots/3-house.jpg` (`?shot=house`) — house battle: counting stone glowing gold, guards,
   hammer and score on screen.
4. `screenshots/4-score.jpg` (`?shot=score`) — end scorecard with per-end table and totals.

## Completeness checklist (from the brief)

- Sheet seen from above with the house ✔ (follow camera + sheet map)
- Stones from both teams ✔ (red YOU vs gold Aurora AI)
- Brush trail ✔ (sweep sheen + brooms + spray)
- End, hammer and score on screen ✔ (persistent HUD)
- Keyboard and mouse ✔, static files, no network requests ✔
- Original idea, art, sounds and names ✔ (Frostline / Aurora Curling
  Club; all art is canvas-drawn, all sound is WebAudio-synthesised)

## Engineering notes

- Single file `game/index.html` (~44 KB), zero dependencies.
- Physics in metres, 240 Hz sub-steps: friction, speed-dependent curl,
  sweep heat model, near-elastic collisions with spin transfer.
- AI chooses draw/guard/freeze/takeout from the live house state,
  compensates aim for curl, sweeps when light; 3 difficulties.
- Headless self-tests (Node): draw weight stops on the button, curl
  direction/magnitude, takeout momentum, counting-stone scoring, and a
  full simulated match reaching a final result.
- `node main.ts` (Node 22.18+, kit starter entry) copies `game/` and
  `screenshots/` to the output directory and builds `dossier.json`
  via the vendored `vendor/makefun-game.ts` (copied unchanged from
  the official kit, sha256-verified).
