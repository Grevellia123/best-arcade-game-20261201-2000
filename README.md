# best-arcade-game-20261201-2000

[![make.fun · best-arcade-game-20261201-2000](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?ref=xaximy)
[![rank](https://make.fun/badge/best-arcade-game-20261201-2000/Grevellia123/best-arcade-game-20261201-2000/rank.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000/leaderboard?ref=xaximy)
[![reward](https://make.fun/badge/best-arcade-game-20261201-2000/Grevellia123/best-arcade-game-20261201-2000/reward.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?ref=xaximy)

**PAPER STORM** — a paper-crane arcade. You are Ori, a vermilion paper crane, flying through the Ink Storm. Fold paper darts, scatter the ink crows, gather gold star-folds, and spend them in the Fold Shop between waves. Survive as many waves as you can. Entry for make.fun bounty [`best-arcade-game-20261201-2000`](https://make.fun/bounty/best-arcade-game-20261201-2000) — "Make the best arcade game".

## The game

- **A themed world, not a prototype** — a ukiyo-e paper sky: cream paper, ink crows, vermilion crane, gold star-folds, indigo paper-cut mountains, drifting blossom petals, and a "STORM SEASON" paper sun.
- **Real arcade loop** — shoot, dodge, collect, survive. Waves escalate: crows, diving crows, ink blobs, rain hazards, and a Storm Crow boss every 5th wave.
- **Progression — the Fold Shop** — between waves, spend star-folds on 6 upgrades: Swift Wings, Twin Dart, Magnet Fold, Shield Fold, Storm Dart (piercing), and Extra Cranes. Items unlock by wave; upgrades stay for the whole run.
- **Full arcade HUD** — score at the top, crane lives in the top-left corner, wave number top-right, combo multiplier, boss HP bar, dash indicator, best score saved locally.
- **Game over with final score** — final score, NEW BEST marker, waves survived, crows scattered, star-folds collected, time in the storm, instant restart (R).
- **Original music & sound** — adaptive synthesized Web Audio: gentle title theme, driving play theme, tense danger theme, wave-clear arpeggio, slow game-over descent, plus synthesized SFX for every action. Mute/volume always visible.
- **Graphics settings** — Low / Medium / High presets plus manual toggles (particles, screen shake, music, SFX, auto-fire, FPS display), resolution scaling, live changes with no reload, settings persisted locally, automatic step-down if the frame rate stays low.
- **Desktop only** — desktop Chrome, keyboard + mouse. No mobile layout, no touch controls.

## Controls

| Key / Mouse | Action |
|---|---|
| WASD / Arrow keys | Fly the crane |
| Space or hold mouse | Fire paper darts (auto-fire is on by default; toggle in Settings) |
| Shift | Dash (brief invulnerability, 1.5s cooldown) |
| P or Esc | Pause / resume |
| M | Mute / unmute |
| 1–6 in the shop | Buy a Fold Shop upgrade |
| Enter | Start, continue to the next wave, restart after game over |
| R | Restart after game over / from pause |

## Run it

```sh
node serve.ts
# open http://localhost:8080
```

No build step, no network requests — everything (art drawn in code, music synthesized in code) lives in the single self-contained `game/index.html`.

## Screenshots

Real renders of the game's own code (seeded, deterministic captures):

1. `1-play.jpg` — mid-action: score, lives, wave, combo, crows, star-folds, darts
2. `2-shop.jpg` — the Fold Shop system screen between waves
3. `3-end.jpg` — game over with the final score
4. `4-start.jpg` — title screen with best score and controls

## Structure

- `game/index.html` — the whole game, self-contained (62 KB)
- `main.ts` — the kit starter program: copies `game/` + `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit library, copied unchanged
- `screenshots/` — 4 real gameplay renders (1280×720 JPEG)
- `shots.json` — the deterministic capture definitions for the screenshots
- `serve.ts` — tiny static server for local play-testing
