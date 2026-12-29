# Frostline — Aurora Curling

[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/beiliangfan-byte/frostline-curling/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/beiliangfan-byte/frostline-curling/reward.svg)

An original, complete curling game that plays offline in a desktop browser
from static files. Built for the make.fun bounty
"Make the best curling game".

## Play

Open `game/index.html` in Chrome (or run
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` and open
`out/game/index.html`). No network, no build step, no assets — one file.

- **Mouse** aims, **hold & release** sets the weight
  (the meter is zoned GUARD / DRAW / HIT / PEEL), with a dotted
  predicted path that already accounts for curl.
- **A / D** sets curl (−2…+2); the stone bends more as it slows.
- **SPACE / hold mouse** sweeps: two animated brooms, snow spray and a
  sheen trail; sweeping carries the stone farther and straighter.
- **M** toggles the synthesised sound (slide rumble, stone clacks,
  sweep swish, score fanfare — all WebAudio, no audio files).

## Rules implemented

- 8 ends, 8 stones per team per end, alternating throws; extra end if tied.
- Hammer (last stone) passes to the team that did not score; blank ends
  keep the hammer.
- Only the team with the stone closest to the button scores, one point
  per stone nearer than the opponent's best.
- Free-guard zone for the first four stones (removed guard is restored,
  thrown stone is removed), hog-line violation removal, back-line and
  side-line outs.
- Camera follows the sliding stone and pulls back for aiming; a sheet
  map in the corner always shows the whole sheet, house and stones.
- End, hammer, score and stones-left are always on screen; counting
  stones glow gold.

## The rival

"Aurora AI" reads the house each throw and picks draws, guards,
freezes and takeouts, compensates its aim for curl, and sweeps its own
stones when they look light. Three difficulties: Rookie, Pro, Olympian
(press 1/2/3 on the title screen).

## Physics

Metre-scale simulation at 240 Hz sub-steps: ice friction, spin-driven
curl that grows as the stone slows and is damped by sweeping, and
near-elastic equal-mass stone collisions with a touch of spin transfer.

## Screenshots

`game/index.html?shot=aim`, `?shot=slide`, `?shot=house` and
`?shot=score` load staged mid-match scenes (aiming overview, sweeping
close-up with brush trail, house battle, end scorecard) for captures.

## License

MIT — see `LICENSE`.
