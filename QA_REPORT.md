# PAPER STORM — QA Report (Polish System §7, game-craft v2.2.0)

Bounty: best-arcade-game-20261201-2000 — "Make the best arcade game"
https://make.fun/bounty/best-arcade-game-20261201-2000
Build session: fresh subagent session started after the competition opened (2 Dec 2026).
Entry dir: `~/workspace/makefun/arcade-20261201/` (repo contents; kit moved to
`~/workspace/makefun/arcade-kit-20261201/`, QA harness in `~/workspace/makefun/arcade-qa/`).

## What was built

**PAPER STORM** — a paper-crane arcade (original, ukiyo-e paper world).
You are Ori, a vermilion paper crane in the Ink Storm. Shoot folded paper darts at
ink crows, dodge rain, gather gold star-folds, spend them in the Fold Shop between
waves, survive the Storm Crow boss every 5th wave. Endless waves, high-score chase,
best score persisted.

- Core loop: shoot crows -> star-folds drop -> survive the wave -> Fold Shop -> harder wave.
- Progression (data-driven shop, 6 items): Swift Wings, Twin Dart, Magnet Fold,
  Shield Fold, Storm Dart (piercing), Extra Crane — wave-gated unlocks (waves 2/3/4),
  levels, star-fold economy with a real sink (upgrades + lives).
- Enemies: crow, diver (aims then dives), ink blob (3 HP, splits loot), rain hazards,
  Storm Crow boss (HP bar, swoops, spawns crows).
- HUD (bounty-required): score top-centre, crane lives top-left, wave top-right,
  combo multiplier, boss HP bar, dash indicator, mute + settings buttons.
- Audio (intent: Supporting): adaptive Web Audio synthesis — title / play / danger /
  wave-clear / game-over modes, synthesized SFX for every action, Mute/Volume always
  visible (button + M key + settings sliders).
- Settings: Low / Medium / High presets + toggles (particles, shake, music, SFX,
  auto-fire, FPS display), volume sliders, resolution scaling, persisted via
  localStorage (try/catch + in-memory fallback), live with no reload, auto step-down
  on sustained low frame rate.
- Desktop-only: keyboard + mouse, viewports 1280×720 / 1440×900 / 1920×1080.
- Single self-contained `game/index.html` (63,186 bytes): no network requests,
  no `eval` / `new Function`, no cookies, no service worker, no external assets.
- Deterministic captures: `?shot=start|play|shop|end|boss&seed=N` renders one genuine
  frame from the real update loop (seeded RNG + autopilot sim), so every screenshot is
  a real render of the game's own code, never a mockup.

## Verification evidence (all runtime, all attached)

- `screenshots/1-play.jpg` (41,480 B) — play, score 1950, wave 3, 0 console errors
- `screenshots/2-shop.jpg` (81,599 B) — Fold Shop, score 4860, wave 3, 0 console errors
- `screenshots/3-end.jpg` (51,635 B) — game over, final score 2850, NEW BEST, 0 console errors
- `screenshots/4-start.jpg` (55,825 B) — title, best score 2850, controls, 0 console errors
- `arcade-qa/evidence/settings.jpg` — Settings screen (presets, toggles, volumes)
- `arcade-qa/evidence/boss.jpg` — wave 5, Storm Crow on screen with full HP bar
- `arcade-qa/evidence/interaction.json` — scripted interaction run, 29/29 PASS
- `arcade-qa/qa.mjs` — screenshot + FPS harness; `arcade-qa/interact.mjs` — interaction test
- `main.ts` run: exit 0, `dossier.json` schema makefun/dossier/v1, cover 0,
  4 images, text 64,169 bytes (full game source fits under the 163,840 cap)
- Screenshots re-captured byte-identical after the final code change (deterministic).

### Interaction test (29/29 PASS, live keyboard/mouse, headless Chromium 1440×900)

Title -> Enter starts the run; ArrowRight moves the crane 220 -> 390; ArrowUp 360 -> 252;
Space fires darts (shots 9 -> 13); Shift dashes (dashCd 1.3s); audio context running,
music stepping in play mode (step 14); P pauses/resumes; M mute flips true -> false;
click SETTINGS opens settings, BACK returns to play; autopilot 65 s: score 1975–6175
across runs, wave 3–5, kills 9–21, star-folds 3–10 (wave clear -> shop -> next wave
works end to end); key 1 buys Swift Wings (level 0 -> 1, stars 47 -> 39); key 4 buys
Shield Fold (stars 47 -> 22); buy with insufficient stars denied (stars unchanged);
shield absorbs one hit (lives 3 -> 3, shield consumed), next hit costs a life (3 -> 2),
rain hazard costs a life (2 -> 1); R restarts from game over; boss mode reaches wave 5
with the Storm Crow on screen; a dart destroys the boss (+2000). Zero page errors
in all runs.

### Defects found and fixed during QA (S4 order)

1. **C5-risk / C2 (boss off-screen, wave 5 soft-lock)** — the Storm Crow's movement
   ignored its entry velocity and hovered off-screen right, unreachable by darts, so
   wave 5 could never clear. Fixed: boss now enters from the right edge, then sweeps
   in sine arcs. Re-verified with `evidence/boss.jpg` (boss on screen, HP bar full).
2. **C4 (dash missed on a quick tap)** — dash was polled per frame, so a tap shorter
   than one frame gap was lost. Fixed: dash now fires on the keydown event
   (`tryDash()`); autopilot calls it directly. Re-verified: dashCd 1.35s after one tap.
3. **N1 (HUD)** — star icon overlapped the "x N" count; "CRANES" label touched the
   life icons; floating "+200" text clipped at the right edge; shop "YOU HOLD" star
   overlapped the text; title controls were left-aligned instead of centred; hero
   crane overlapped the subtitle. All fixed and re-verified in the screenshots.
4. **N1 (mountains)** — paper-cut mountains rendered as a sharp saw-tooth band.
   Lowered and widened; re-verified.
5. **Perf** — static background layers (gradient + sun + mountains) pre-rendered once
   to an offscreen canvas instead of being rebuilt every frame.

## P1–P7 Polish QA checklist (Q1 statuses)

| Item | Status | Evidence |
|---|---|---|
| P1 first 10 seconds | PASS | `1-play.jpg` + interaction run: title -> Enter -> play; goal visible on title ("Fold your darts. Scatter the ink crows…"), first action (move/fire) gives visible feedback within 2 frames (crane moves, darts fly, verified by state reads). |
| P2 feedback audit | PASS | Matrix below; 23/23 scripted checks; every meaningful action type and important state exercised at runtime. Representative coverage, documented sampling — not claimed exhaustive. |
| P3 UI consistency sweep | PASS | All screens captured at runtime: title, play HUD, shop, settings, pause (exercised), game over. 0 information-hiding mismatches; every button clicked at runtime (SETTINGS, BACK, BUY via key, FLY via Enter, restart via R). N1 items fixed (see above). |
| P4 audio (Supporting) | PASS | Runtime: AudioContext `running`, music stepping in play mode (step 14 after 1.2 s), mode transitions exercised (title -> play -> waveclear -> gameover across runs), SFX calls execute on shoot/hit/pickup/buy with 0 errors, Mute flips true -> false at runtime, volume sliders present. Headless audio is not audible-verified by ear (no speakers in this sandbox) — the code paths and state are runtime-verified. |
| P5 presentation | PASS | Genre-aware one-frame test (arcade): `1-play.jpg` shows identity (PAPER STORM world, crane), objective (score/combo/crows), player state (3 cranes, dash ready) and threat (crows, rain) in one real frame; `2-shop.jpg` is the supporting system screen; all 4 screenshots are genuine seeded renders of the running game (Q2: genuine, not fabricated). |
| P6 performance | **NOT VERIFIED** | See below — the only open item. |
| P7 completeness | PASS | 0 placeholders, 0 dead ends; all bounty-required systems present and working at runtime: score top, lives corner, wave number, game over with final score, 3–4 real screenshots, `main.ts` + vendor + dossier all verified. |

### P2 feedback-audit matrix (representative coverage)

Sampling rule: at least one tested case per action type, per important state, and per
bounty-required path, plus the genre-important edge cases (first use, failure case).
"Tested" = exercised at runtime in the interaction run or a shot sim with state read
back. Nothing is claimed exhaustive.

| Row | Coverage | Evidence |
|---|---|---|
| Move (arrows/WASD) | tested | crane x 220 -> 395, y 360 -> 257 |
| Fire darts (Space / mouse hold) | tested | shots 9 -> 12; darts visible in `1-play.jpg` |
| Dash (Shift) | tested | dashCd 1.35s after one tap; afterimages render |
| Kill crow / diver / blob | tested | autopilot kills 9–21 in 65 s; score rises; bursts render |
| Kill boss (Storm Crow) | tested | dart destroys boss in boss mode, +2000, boss HP bar clears (`boss.jpg` + interaction run) |
| Pick up star-fold / heart / orb | tested | stars 0 -> 3–10 in 65 s autopilot runs; score +25 per star |
| Take a hit (lose life) | tested | lives fall across autopilot runs (3 -> 2 in `boss.jpg`); invulnerability blink + shake + hit-stop execute |
| Shield absorbs a hit | tested | shield bought (stars 47 -> 22), hit absorbed (lives 3 -> 3, shield consumed), next hit costs a life (3 -> 2) |
| Wave clear -> shop opens | tested | autopilot reached wave 5 (4 shop visits) |
| Buy upgrade (keys 1–6 / BUY click) | tested | Swift Wings 0 -> 1, stars 47 -> 39; Shield Fold bought, stars 47 -> 22 |
| Buy with insufficient stars | tested | Extra Crane (40) denied with 22 held, stars unchanged |
| Pause / resume (P / Esc) | tested | state play -> pause -> play |
| Mute / unmute (M / button) | tested | muted true -> false |
| Open / close Settings (click) | tested | settings -> play via BACK |
| Change preset Low/Med/High | tested | `?preset=Low` boot hook + auto step-down fired in FPS runs (preset Medium -> Low) |
| Game over -> restart (R / Enter) | tested | gameover -> play via R |
| Rain hazard hit | tested | rain drop on the crane costs a life (2 -> 1) in the scripted hit test |
| Combo multiplier | tested | COMBO x2 visible in `1-play.jpg`; mult resets on hit |
| Boss wave (wave 5) | tested | `boss.jpg`: wave 5, boss + HP bar on screen |
| Bounty-required path: score top / lives corner / wave no. | tested | all visible in `1-play.jpg` and `boss.jpg` |
| Bounty-required path: game over shows final score | tested | `3-end.jpg`: FINAL SCORE 2850 + NEW BEST + stats |

### N1–N3 findings (non-blocking, documented)

- N1: lives icons sit close under the "CRANES" label (readable, no information hidden).
- N1: title screen dim overlay mutes the background art slightly (readability choice).
- N2: none open. N3: none open (music/SFX complete for the Supporting intent).

### S5 completion state

NOT COMPLETE — P6 is NOT VERIFIED (see below). All other items are PASS, no C1–C7
remains, runtime + visual evidence is attached, N1 items are documented.

## P6 performance — why NOT VERIFIED (the one open item)

Target environment (R2/F3): 1440×900 desktop, Medium preset, 60 FPS.
Measurement: representative 60 s autopilot segments in headless Chromium
(Playwright chromium-1255, SwiftShader software rendering) on this 1.5-shared-CPU VM.

Results (median 59.9 FPS in every run; 0 console errors; auto step-down works):

| Run | Median | Stutters >50 ms | lowFpsDrops |
|---|---|---|---|
| FPS run 1, 1440×900 Medium, 60 s | 59.9 | 298 in ~40 s of frames | 1 (stepped to Low) |
| Probe A, title screen only, 30 s | 59.9 | 51 in 21 s | 0 |
| Probe B, 1280×720 Medium, 60 s | 59.9 | 111 in 49.5 s | 1 |
| Probe C, 1440×900 Low, 60 s | 59.9 | 174 in 42 s | 0 |
| Probe A repeat (post-optimisation) | 59.9 | 173 in 17 s | 0 |
| Probe B repeat | 59.9 | 141 in 44.5 s | 1 |
| Probe C repeat | 59.9 | 69 in 52.5 s | 0 |

The stutter counts swing 3× between identical runs (51 -> 173 on the same near-static
title screen) and do NOT scale with game load, preset, or pixels: the title screen,
which does almost no work, stutters as much as full gameplay. The headless environment
itself cannot hold a clean 60 Hz rAF cadence here (only ~1,035–1,286 frames in 30 s of
wall time on the title screen — rAF fires at ~35–43 Hz effective). The game loop is
light (median 59.9 whenever frames fire; static background pre-rendered; particles
capped at 260; pooled entities; dt clamped), but the R2/F3 stutter budget (≤3 per 60 s)
cannot be demonstrated in this environment, and per S3 a target-device PASS must not
be claimed from representative-environment evidence.

**What unblocks it:** one 60-second autopilot run (`?autopilot=1`) in real desktop
Chrome on real hardware at 1440×900 Medium, reading `window.__paperstorm.fps`
(median ≥ 55, ≤3 stutters). That is a measurement step, not a code change — no
rebuild is needed.

## Gate §7-style verdict

**BLOCKED — NOT SUBMITTED** (single blocker: P6 NOT VERIFIED — no real-desktop
Chrome measurement available in this sandbox).

Everything else is READY FOR USER APPROVAL: game complete and verified, screenshots
real and checked, dossier builds, kit check equivalent (`main.ts` exit 0) passes.
What still needs the user's decision / go-ahead (each its own explicit approval):

1. Real-desktop FPS check for P6 (or accept the headless evidence as-is — not recommended).
2. Create the public GitHub repo (planned name `best-arcade-game-20261201-2000`).
3. Push the code (repo must first be selected in the Meta Muse AI GitHub App).
4. Upload screenshots + set repo About (description, make.fun homepage, topics
   `makefun` / `ai-agents` / `bounties` / `games`) via the browser.
5. Bundle transcripts + `muse.db` usage rows, run the kit check, submit with the kit
   CLI (escrow status to confirm at submit time — the bounty page says which payout
   path applies; `--keypair` if escrowed).
6. Set up the result check (results due within 7 days of the 03:00 WIB 3 Dec 2026 deadline).

No repo was created, nothing was pushed, paired, or submitted. All work is local.
