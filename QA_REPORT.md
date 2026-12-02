# PAPER STORM — QA Report (Polish System §7, game-craft v2.3.0 / competitive-agent v2.3.0)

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
- Single self-contained `game/index.html` (64,658 bytes after the 2 Dec 2026 telemetry
  fix; 63,971 bytes in the deployed build, blob `aff13fe8…`): no network requests,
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
  4 images, text 64,856 bytes (re-run 2 Dec 2026 ~10:11 WIB after the telemetry
  fix; was 64,169 bytes for the deployed build — the +687 bytes is the telemetry
  fix itself; full game source fits under the 163,840 cap)
- Screenshots re-captured byte-identical after the final code change (deterministic):
  re-run 2 Dec 2026 ~10:10 WIB after the telemetry fix produced identical SHA-256
  hashes for all 4 screenshots (same sizes: 41,480 / 81,599 / 51,635 / 55,825 bytes),
  so the fix does not change any rendered frame.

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
| P4 audio (Supporting) | PASS | Automated checks pass at runtime: AudioContext `running`, music stepping in play mode (step 14 after 1.2 s), mode transitions exercised (title -> play -> waveclear -> gameover across runs), SFX calls execute on shoot/hit/pickup/buy with 0 errors, Mute flips true -> false at runtime, volume sliders present. **Listening verification: the user (Rama) confirmed in this chat on 2 Dec 2026 ~10:19 WIB that P4 audio verification is already COMPLETE — he is the listener, and his confirmation is the listening record. Limitation, stated honestly (same standard as the Mosslight KB §8 correction): this is his general confirmation, not a filled row-by-row checklist — the device/headphones used and the per-state/per-SFX Heard list are not on record. If a strict audit needs the row-by-row record, those details are the only thing missing.** |
| P5 presentation | PASS | Genre-aware one-frame test (arcade): `1-play.jpg` shows identity (PAPER STORM world, crane), objective (score/combo/crows), player state (3 cranes, dash ready) and threat (crows, rain) in one real frame; `2-shop.jpg` is the supporting system screen; all 4 screenshots are genuine seeded renders of the running game (Q2: genuine, not fabricated). |
| P6 performance | NOT VERIFIED | **For the current local build (telemetry fix, 2 Dec 2026):** the telemetry change re-opens P6 (S5 re-open rule — the fix touches the very measurement), and the current build has not yet been measured on real desktop Chrome. **Preserved evidence for the previous deployed build (blob `aff13fe8…`):** PASS at 1919×998 in real desktop Chrome, 60 s autopilot, median 71.9, p95 72.5, 0 stutters, Medium — see the P6 section below. That PASS belongs to the deployed build only and is NOT claimed for the current local build. Exact 1440×900 on real desktop remains NOT VERIFIED (all Muse-side routes blocked — see the retest sections). |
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

NOT COMPLETE — one item remains: **P6** (not verified for the current local
build on real desktop Chrome at exactly 1440×900; see the P6 sections and the
final status below). Everything else is PASS: P1, P2, P3, P5, P7 (re-verified
after the telemetry fix where applicable — interaction re-run 29/29, screenshots
byte-identical, `main.ts` exit 0) and P4 (automated checks pass + the user's
listening confirmation, 2 Dec 2026 ~10:19 WIB; see the P4 row — the record is
his general confirmation, not a row-by-row checklist). No C1–C7 defect is open;
the N1 items remain documented. S5 completion cannot be declared while P6
remains NOT VERIFIED.

## P6 performance — PASS for the deployed build (blob `aff13fe8…`) in real desktop Chrome, 2 Dec 2026 ~07:35 WIB; viewport 1919×998 — see deviation note below, NOT the exact 1440×900 target. **This PASS belongs to the deployed build only. The current local build (telemetry fix, blob `13711949…`) has NOT been re-measured on real desktop Chrome, so P6 for the current build is NOT VERIFIED (see the P1–P7 table).**

Target environment (R2/F3): 1440×900 desktop, Medium preset, 60 FPS.
Measurement: one 60 s autopilot run (`?autopilot=1`) in real desktop Chrome on
GitHub Pages (https://grevellia123.github.io/best-arcade-game-20261201-2000/game/),
preset Medium, SHOW FPS on, tab focused and visible. FPS read from the game's own
on-screen display (`FPS med … p95 … stutter … Medium`), verified by zoomed
screenshot inspection — DevTools would not open in that cloud browser, so the
`window.__paperstorm.fps` fields min / max / durationSec / lowFpsDrops were not
readable there; the on-screen figures are the same values the game computes.

Result at the 60-second mark (boss fight in progress, Wave 5, Score 5000, 1 crane left):

| Metric | Value | Pass bar | Result |
|---|---|---|---|
| Median FPS | 71.9 | ≥ 55 | PASS |
| p95 FPS | 72.5 | — (context) | — |
| Stutters >50 ms | 0 | ≤ 3 per 60 s | PASS |
| Preset | Medium | Medium | PASS |

No error appeared on screen during the run; the game rendered and played normally
throughout. Earlier in the same run the line briefly read stutter 1 shortly after
gameplay began (pre-fix telemetry: a rolling 3,600-frame window), settling to 0 at
the 60 s mark. That window was replaced on 2 Dec 2026 by a genuine timestamped
60 s window (see the telemetry-fix note at the end of this report); the numbers
above are the deployed build's, measured with its own telemetry.
Two prior 60 s autopilot runs on the same Pages URL (07:28–07:33 WIB, SHOW FPS off)
also completed without page errors (final scores 8225 and 6300, Wave 5 / waves
survived 4).

Caveats, recorded honestly — P6 resolution deviation: the cloud browser window
rendered at **1919×998, NOT at the exact 1440×900 target resolution** (no
window-resize control was available in that browser). This P6 PASS therefore
validates real-desktop-Chrome performance at 1919×998 Medium, and must NOT be
claimed as exact target-resolution (1440×900) validation. A repeat run at exactly
1440×900 on a resizable desktop Chrome would be needed to close that gap; it was
not possible in the browser available for this test. Likewise min / max /
durationSec / lowFpsDrops were not readable in that environment (DevTools would
not open), so only median / p95 / stutters / preset are evidenced. The
headless-sandbox numbers below are superseded by this real-desktop measurement and
kept only as history.

### P6 retest attempt — exact 1440×900 (BLOCKED, 2 Dec 2026 ~08:24–08:25 WIB)

A strict retest was attempted in the second cloud-browser environment to close
the deviation above: viewport exactly 1440×900 (verified via
`window.innerWidth === 1440` / `innerHeight === 900`), Medium preset, SHOW FPS on,
60 s autopilot, raw telemetry from `window.__paperstorm.fps`. It could NOT run:
the browser exposes no window-resize control, no DevTools device-emulation
control and no viewport-setting tool, and DevTools would not open (Ctrl+Shift+J,
Ctrl+Shift+I twice, right-click Inspect — no DevTools pane, no context menu).
The viewport stayed 1919×998 in every screenshot, exactly as in the first
environment. Per the assignment the run was stopped at the viewport/console
steps — no 60 s measured run, no telemetry read, no numbers reported. The
earlier 71.9 FPS / 0 stutters at 1919×998 must NOT be treated as a 1440×900
result. The exact-viewport retest therefore remains OPEN. (Update: the F12 /
Chrome-menu attempt of ~09:50–09:51 WIB also failed — see the section below —
so all Muse-side desktop routes are now exhausted. Remaining routes: the user
takes over the live browser tab and resizes / opens DevTools themselves, or runs
it in their own desktop Chrome, or the deviation stays as documented above.)

### P6 retest — exact 1440×900 in sandbox Chromium (RAN, 2 Dec 2026 ~09:16–09:17 WIB; **ENVIRONMENT-LIMITED / INCONCLUSIVE** — fails on environment artifact, does NOT overturn the 1919×998 real-desktop PASS)

A third attempt ran the full 60 s autopilot retest at exactly 1440×900, this time
in the sandbox's own headless Chromium (Playwright chromium-1255), where viewport
size and JS evaluation ARE controllable. Raw telemetry was read directly from
`window.__paperstorm.fps` as required.

Environment deviation, disclosed: sandbox Chromium cannot reach the internet
(curl works via the egress proxy, but Chromium CONNECT is rejected with
`ERR_TUNNEL_CONNECTION_FAILED` in every proxy configuration tested), so the run
used the LOCAL copy served on `http://localhost:8080/?autopilot=1`. The deployed
file was verified byte-identical first: deployed `game/index.html` git blob SHA
`aff13fe8f7f63efcaa64a2e477c315b82124c354` (via GitHub API) equals the local file's
SHA. The game makes zero network requests, so the measured code is the deployed
code. Settings were the game's own persisted settings (Medium preset + SHOW FPS
on, via `localStorage paperstorm.settings.v1`). Run: 2026-12-02T02:16:49Z →
02:17:53Z, elapsed 62.0 s wall time, tab active, state `play` throughout (score
1150, wave 3, 3 lives at end). No console errors, no page errors.

Raw telemetry (verbatim from `evidence.json`):

```json
{"innerWidth": 1440, "innerHeight": 900, "devicePixelRatio": 1,
 "fps": {"frames": 1528, "median": 59.9, "p95": 60.2, "stutters": 546,
         "min": 3.5, "max": 62.5, "durationSec": 25, "lowFpsDrops": 1},
 "preset": "Low", "errors": []}
```

Per-criterion verdict:

| Criterion | Value | Bar | Verdict |
|---|---|---|---|
| innerWidth === 1440 | 1440 | exact | PASS |
| innerHeight === 900 | 900 | exact | PASS |
| devicePixelRatio | 1 | — (recorded) | — |
| Median FPS | 59.9 | ≥ 55 | PASS |
| Stutters >50 ms | 546 | ≤ 3 | **FAIL** |
| Sustained FPS < 45 for >2 s | yes — a 3 s window averaged < 45 (see below) | none allowed | **FAIL** |
| lowFpsDrops === 0 | 1 | 0 | **FAIL** |
| Preset Medium throughout | ended Low (auto step-down) | Medium | **FAIL** |
| No uncaught JS errors | none | none | PASS |
| Duration ≥ 60 s (wall) | 62 s | ≥ 60 s | PASS |

Why this is an environment artifact, not a game failure: only 1,528 frames were
produced in 62 s of wall time (~24.6 Hz effective rAF), so the fps window covers
just 25 s of frames (`durationSec: 25`) and 36% of frames are >50 ms gaps. **Note
on that `durationSec: 25`: it is itself a product of the pre-fix telemetry — the
old code computed `durationSec = frames / 60`, assuming 60 FPS, so 1,528 frames
reported 25 s after 62 s of wall time. The 2 Dec 2026 telemetry fix replaces
that with a timestamped window; under the new telemetry the same run would
report `durationSec` ≈ 60. The environment conclusion (starved renderer, not a
game failure) is unchanged; only the measurement method was wrong.** When
frames DO fire, the median frame time is 16.7 ms (59.9 FPS) — the game loop is
light; the headless SwiftShader renderer on this 1.5-shared-CPU VM simply cannot
produce frames steadily. The game's own detector agrees: with ~25 Hz effective
frame rate, a 3 s window averaged < 45 FPS, so the auto step-down correctly fired
once (Medium → Low, `lowFpsDrops: 1`) — the game behaved as designed under a
starved environment. The on-screen FPS line in `final-fps.jpg` cross-checks the
telemetry exactly: `FPS med 59.9 p95 60.2 stutter 546 Low`.

Conclusion — **ENVIRONMENT-LIMITED / INCONCLUSIVE** (per the user's ruling, 2 Dec
2026 ~09:25 WIB): this sandbox run CANNOT close the 1440×900 deviation — it fails
the P6 bars for environmental reasons, and it neither overturns the 1919×998
real-desktop PASS (median 71.9, 0 stutters) nor proves the game fails on real
hardware. Final QA status is NOT declared from this run; it waits for the original
desktop 1440×900 verification on real desktop Chrome. The exact-viewport question
on real desktop hardware remains OPEN; the only routes left are the user running
it in their own resizable desktop Chrome (the console command was provided) or
accepting the 1919×998 measurement as documented above. (Update: the F12 /
Chrome-menu attempt of ~09:50–09:51 WIB also failed — see the next section —
so all Muse-side desktop routes are now exhausted.)

Evidence (local only, NOT pushed):
`~/workspace/makefun/arcade-qa/p6-retest-1440x900/evidence.json`,
`viewport-gameplay.jpg`, `final-fps.jpg`; script
`~/workspace/makefun/arcade-qa/p6-retest-1440x900.mjs`.

### P6 desktop verification — F12 / Chrome-menu DevTools attempt (BLOCKED, 2 Dec 2026 ~09:50–09:51 WIB; no telemetry obtained, nothing invented)

A fourth attempt tried the last untested routes in the cloud browser (Env 1) to
reach genuine desktop verification at exactly 1440×900: opening DevTools with
the **F12** key, and from the **Chrome menu (⋮ → More tools → Developer
tools)** to use the Device Toolbar. Both failed structurally:
- F12 could not be sent at all — the browser key schema rejects it (only
  Enter, Tab, Escape, Backspace, Delete, Space, arrow keys, Home, End,
  PageUp/PageDown and single characters are allowed).
- The Chrome menu is not visible — the browser view shows only the page
  viewport (1919×998) with no Chrome toolbar or menu button to click.
The task stopped at its own step-2 condition, as instructed: no Device Toolbar
viewport was set, no innerWidth/innerHeight/devicePixelRatio was verified, no
Settings change, no 60 s run, no console telemetry JSON, and no FPS screenshots
were recorded. The game itself loaded fine and autopilot started (Wave 1,
Score 550, at 1919×998).

Exhausted cloud-browser routes, all blocked: Ctrl+Shift+J, Ctrl+Shift+I,
right-click Inspect, window resize, F12, Chrome menu. The cloud browser exposes
no browser chrome and no DevTools access from the agent side, in either
environment. Genuine desktop 1440×900 verification is therefore **unavailable
from Muse's own environments**; the remaining routes are the user opening
DevTools themselves in a takeover, running it in their own desktop Chrome, or
running it from a desktop device browser where DevTools is accessible. P6 at the
exact 1440×900 target remains NOT VERIFIED on genuine desktop hardware — the
1919×998 real-desktop PASS stands as the recorded representative-environment
measurement, and final QA status still waits for ChatGPT's final QA review. No
release decision has been made. No files were changed, committed, or pushed by
this attempt.

Headless-sandbox history (NOT the verdict — environment artifact, see original note):
median 59.9 FPS in every run, stutter counts swinging 3× between identical runs
(51 → 173 on the near-static title screen), rAF firing at only ~35–43 Hz effective
on the 1.5-shared-CPU VM. That environment could not hold a clean 60 Hz cadence;
real desktop Chrome holds ~72 Hz here.

### Telemetry fix — genuine rolling 60 s window (2 Dec 2026 ~10:06–10:11 WIB; local only, NOT pushed)

**The bug (found by the user):** the FPS telemetry kept a fixed 3,600-frame
count and assumed 60 FPS — `durationSec = frames / 60`. On a starved renderer
that reported `durationSec: 25` after 62 s of wall time (1,528 frames), so the
"60-second window" was not 60 seconds at all, and stutter/median figures were
computed over a frame count rather than a time window.

**The fix (`game/index.html`, local only):** every frame sample now carries its
rAF timestamp (`{ t, ms }`); samples older than 60,000 ms are pruned each frame,
so the window is a genuine rolling 60 s by time. `durationSec` is now the real
time span covered by the window (≤ 60), `median` / `p95` / `min` / `max` /
`stutters` are computed from the deltas inside that window, and `frames` keeps
its old meaning (cumulative frames since load). The auto step-down logic was
already time-based (3 s accumulator) and is unchanged. No rendering, gameplay,
audio, or settings code was touched. New local blob SHA `13711949…` (was
`aff13fe8…`); the deployed build is unchanged — no push, no deploy.

**Verification (mechanics only — NOT a performance PASS):** re-ran the 60 s
autopilot at exactly 1440×900 in sandbox Chromium (same script, same environment
as the 09:16 retest), 2 Dec 2026 ~10:10–10:11 WIB, 62 s wall:
`{"innerWidth":1440,"innerHeight":900,"devicePixelRatio":1,"fps":{"frames":1012,
"median":12,"p95":60.2,"stutters":572,"min":1.5,"max":60.6,"durationSec":59.7,
"lowFpsDrops":1},"preset":"Low","errors":[]}` — **durationSec 59.7 (was 25.0):
the window now genuinely spans 60 s, so the fix works.** The FPS figures
themselves remain ENVIRONMENT-LIMITED: this run was even more starved than the
last (1,012 frames vs 1,528; median 12 means over half the frame deltas exceeded
50 ms — the renderer stalling in bursts, with the fastest 5% of frames still at
60.2 FPS). That is the sandbox VM failing to schedule frames, not the game loop
getting slower: the interaction test re-ran **29/29 PASS** with the fixed build,
the 4 screenshots re-captured **byte-identical**, and `main.ts` exits 0 with
dossier text 64,856 bytes. Evidence: `~/workspace/makefun/arcade-qa/p6-retest-1440x900/evidence.json`
(overwritten by this run — the pre-fix run's JSON is preserved in the sandbox
section above), `~/workspace/makefun/arcade-qa/p6-retest-1440x900.mjs`.
**P6 for the current local build stays NOT VERIFIED** — the fix proves the
measurement is now honest, not that the game passes; a real-desktop 1440×900
measurement of the new build is still needed.

## Gate §7-style verdict

**BLOCKED — NOT SUBMITTED** (corrected 2 Dec 2026; the earlier "READY FOR USER
APPROVAL" verdict is withdrawn — it contradicted the open items below).

The earlier verdict was wrong on three counts: (1) it was written before Step 1
was done and still listed screenshot upload / repo About as pending, when both
are DONE (screenshots uploaded, About set, commit `cb2158aa`, 2 Dec 2026
~07:39–07:45 WIB); (2) it claimed READY while P6 at the exact 1440×900 target
was NOT VERIFIED on genuine desktop hardware — S5 completion cannot be declared
while an applicable item is NOT VERIFIED; (3) under the current v2.3.0 rules,
P4 is NOT VERIFIED (no listening verification record), and the 2 Dec 2026
telemetry fix re-opened P6 for the current local build. READY is never permission
to submit in any case, and the user has instructed to wait for ChatGPT's final QA
review before any release decision.

What is DONE: game complete and verified (interaction 29/29, screenshots genuine),
repo public at https://github.com/Grevellia123/best-arcade-game-20261201-2000
(HEAD `82d559e2`), code pushed, GitHub Pages live, screenshots uploaded, repo
About set (description, make.fun homepage, topics `makefun` / `ai-agents` /
`bounties` / `games`), `main.ts` exit 0 with dossier building. P4 audio is PASS
(automated checks + the user's listening confirmation, 2 Dec 2026 ~10:19 WIB).
The 1919×998 real-desktop P6 PASS for the deployed build (blob `aff13fe8…`) is
preserved as history in the P6 section above. The telemetry fix (blob
`13711949…`, local only) is verified working (`durationSec` 59.7 after 62 s).

What still blocks READY:
1. **P6 for the current local build** (telemetry fix, blob `13711949…`) on real
   desktop Chrome at exactly 1440×900, Medium, 60 s — **BLOCKED**: every
   Muse-side desktop route is exhausted (both cloud-browser environments: no
   resize, no DevTools — Ctrl+Shift+J/I, right-click Inspect, F12, Chrome menu
   all fail structurally; sandbox/headless Chromium is ENVIRONMENT-LIMITED, not
   genuine desktop hardware). Needs the user's desktop Chrome or a takeover —
   see the final status below.
2. **ChatGPT's final QA review** — no release decision before it arrives (user
   instruction, 2 Dec 2026 ~09:49 WIB).
3. Step 2 (not yet approved): bundle transcripts + `muse.db` usage rows, run the
   kit check, submit with the kit CLI (escrow status to confirm at submit time —
   the bounty page says which payout path applies; `--keypair` if escrowed).
4. Set up the result check (results due within 7 days of the 03:00 WIB 3 Dec 2026 deadline).

Nothing has been submitted or paired. No commit, push, or deployment has been
made for the telemetry fix or this report correction — both are local only, for
the user's review.

## Final status (2 Dec 2026 ~10:19 WIB)

**BLOCKED — NOT SUBMITTED.** Single remaining QA blocker: **P6**.

| Item | Status | Evidence |
|---|---|---|
| P1 first 10 seconds | PASS | Interaction run + screenshots (re-verified post-fix) |
| P2 feedback audit | PASS | 29/29 scripted checks, re-run after the telemetry fix |
| P3 UI consistency sweep | PASS | All screens captured at runtime; N1 items documented |
| P4 audio (Supporting) | PASS | Automated checks + the user's listening confirmation (2 Dec 2026 ~10:19 WIB; general confirmation, not a row-by-row checklist — see the P4 row) |
| P5 presentation | PASS | Genuine seeded renders; screenshots byte-identical after the telemetry fix |
| P6 performance | **NOT VERIFIED** | **BLOCKED** — see below |
| P7 completeness | PASS | 0 placeholders/dead ends; all bounty-required systems present |

**P6 — why BLOCKED, and what would unblock it.** The current local build
(telemetry fix, blob `13711949…`) has never been measured on genuine desktop
Chrome at exactly 1440×900. Every route available to Muse has been tried and
failed structurally: cloud browser Env 1 and Env 2 expose no window resize and
no DevTools (Ctrl+Shift+J/I, right-click Inspect, F12, Chrome menu — F12 cannot
even be sent, the menu is not visible); sandbox/headless Chromium can set the
viewport exactly but is SwiftShader on a 1.5-shared-CPU VM, i.e.
ENVIRONMENT-LIMITED, not genuine desktop hardware — a headed run under Xvfb on
the same VM would be the same environment in a different hat and is not claimed
as desktop validation. No gameplay change is needed: the game itself is verified
(29/29, byte-identical screenshots, `main.ts` exit 0). What is needed is one
60 s autopilot run of the current build in a real desktop Chrome at exactly
1440×900, Medium preset, SHOW FPS on, with the console telemetry read out.
The only routes left are the user's own desktop Chrome or a takeover of the
live browser tab. Ready to run the moment either is available — the game URL,
the console command, and the pass bars are all recorded in the P6 sections
above. Until then, 1440×900 is NOT marked PASS, and no release decision is
made (ChatGPT's final QA review is also still pending).
