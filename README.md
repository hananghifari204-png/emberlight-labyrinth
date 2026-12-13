[![make.fun bounty](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/hananghifari204-png/emberlight-labyrinth/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/hananghifari204-png/emberlight-labyrinth/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

# Emberlight Labyrinth

![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Offline](https://img.shields.io/badge/offline-no%20network-blue)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Single-file game](https://img.shields.io/badge/game-single--file%20HTML-orange)
![Five halls](https://img.shields.io/badge/halls-5-purple)

![Ember Vault mid-run: brass key found, exit marked on the minimap, lantern-oil timer, steps, gems and score on the HUD](screenshots/1-play.png)

An original, complete maze game that plays offline in a desktop browser from
its own static files. Carry a lantern through five sunken halls — Moss Crypt,
Ember Vault, Frost Gallery, Violet Deep and the Gilded Heart. In each hall:
find the brass key, dodge the sentinels that hunt your light and the spike
traps, gather gems and power-ups (shield, lantern oil, swift boots, star
chart), and reach the glowing way out before the lantern oil — the timer —
runs dry. The minimap only fills in where your lantern has actually been, so
every hall is explored, not given away.

Every run is timed and counted: lantern-oil timer, step counter, gem counter,
hearts and score are always on the HUD, and clearing a hall pays an oil bonus
(plus a perfect-gem bonus). Mazes are generated fresh from a seed with loops
knocked through the walls, so chases have escape routes; each hall is larger,
with more sentinels and traps than the last. Every restart deals a fresh
maze (append `?seed=123` to pin one exact maze for testing). Fairness is
guaranteed by construction: the start → brass key → exit route is solved
before traps are placed and spike traps never sit on it, a shield power-up
always waits on that safe route in every hall, and stepping on a spike
costs one heart without teleporting you back to the start — so every hall
can always be finished.

## Play

- Open `game/index.html` in a desktop browser (no network, no build step), or
  serve it locally: `node serve.ts`, then open http://localhost:8080.
- **WASD / arrow keys** move; **click a corridor** and the lantern-bearer
  pathfinds there (dotted route shown).
- **P** pause, **R** restart hall, **M** sound on/off. On-screen Pause /
  Restart / Sound buttons work with the mouse too.
- Sound is generated with WebAudio — the game itself has no audio files or
  image assets; all art is drawn on canvas by `game/index.html` itself.

## Layout

- `main.ts` — Node 22 program at the repo root; copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with the
  vendored make.fun library. Run locally with
  `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.
- `vendor/makefun-game.ts` — the make.fun game library, copied from the kit
  unchanged.
- `game/index.html` — the whole game: maze generation, fog of war, minimap,
  sentinels, traps, power-ups, HUD, title / pause / clear / game-over /
  victory screens, and generated sound.
- `screenshots/` — 1-play (cover: Ember Vault mid-run, key in hand,
  exit marked, minimap 79% explored, timer 2:03, 87 steps, score 640),
  2-level (Violet Deep), 3-start (title), 4-end (victory). Each is a real render of the game at
  1280×480, each under 256 KiB, via the built-in
  `?shot=start|play|end|level` staging.
- `shots.json` — the screenshot staging queries.
- `LICENSE` — MIT (OSI-approved).

## Screenshot staging

`game/index.html?shot=start`, `?shot=play`, `?shot=end` and `?shot=level`
stage deterministic scenes of the real game (same code paths as play) so
screenshots show the title, a mid-run maze with minimap/timer/steps, the
victory screen and a later hall.
