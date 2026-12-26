# VAPOR STRIKE

Single-file browser arcade game: 2D top-down fighter jet over a scrolling ocean.
Everything lives in `index.html` (HTML + CSS + canvas JS, no dependencies, no build step);
`README.md` is the public GitHub front page.
Open the file in any browser to play. The name and title are original: keep film and studio
names out of the game and the repo.

## Repo

Public on GitHub: https://github.com/Akashr30/vapor-strike-2d. This file is public too, so keep
private details, internal hostnames and local paths out of it.
Live game: https://vapor-strike.vercel.app/ (Vercel project `vapor-strike`, built from `main`). This is the link to share.
The first address, https://akashr30.github.io/vapor-strike-2d/ (GitHub Pages), still works, but it would break if the GitHub name changes.
- **Every push to `main` goes live** within a few minutes, so test `index.html` before pushing.
  The GitHub Pages copy is cached for 10 minutes, so it can show the old version for a while.
- Commits are made as Akashr30 (set repo-locally). Commit messages and PRs are plain text: no
  co-author lines, no other trailers.

## Controls

MOUSE steer · SPACE lock/cycle targets · F missile · X or LMB guns ·
C flares (while paused, C shows the controls panel) · SHIFT afterburner ·
ESC pause / resume (click also resumes; P was removed) · M / button mute

Touch devices: drag to steer + fire, on-screen LOCK / MSL / FLR / BURN / PAUSE pad
(`#touchUI`, shown only when `isTouch`). Start screen swaps to a touch legend.

## Code map (sections in index.html's single script)

UTILS → CANVAS → AUDIO (all Web Audio, no files) → INPUT → WORLD (ocean/clouds) →
GAME STATE → PARTICLES → WAVES+ENEMIES → BOSS → LOCK-ON → WEAPONS → PLAYER →
HUD → MAIN LOOP

## Design decisions

- Best score persists across sessions via `localStorage` key `vaporStrikeBest`
  (`loadBest`/`saveBest`, loaded at boot, written in `gameOver` only when beaten).
  All access is try/catch-wrapped so private-mode / restricted `file://` falls back
  to in-memory. `G.newBest` drives the "★ NEW BEST ★" flash on the game-over screen.
- Boss every 5th wave: 5 turret hardpoints, individually lockable, +1500 bonus.
- Lock-on is deliberately forgiving: auto-reacquires nearest target on kill,
  clamps reticle to screen edge for off-screen targets, hardens at 0.6s.
- Enemies leash back toward the player beyond 1500px (never let a wave stall).
- Slow-mo (timeScale 0.3) on wave clear and boss kill; pause freezes it.
- HUD is green monochrome except hardened-lock reticle and missile warning (red by spec).
  Top-left: SCORE, BEST (all-time; shows max(best, score) so it climbs during a record run),
  WAVE, KILLS (this run only; a boss counts as one kill). Radar shows your own missiles in
  flight as white blips.
- Only one view: **top-down**, north-up. The heading-up view (V key) was removed on 2026-12-25
  because the spinning world caused nausea; don't bring it back. World→screen drawing goes
  through `w2s`.
- Player sprite is an Su-57-inspired planform drawn from mirrored halves
  (`ctx.scale(1, s)` for s in [1,-1]) in `drawPlayer`: chined nose at x=28, trapezoid
  wings + LEVCON, all-moving stabilators, canted tails, twin nozzles. The ±3.2 lateral
  nozzle offset is shared by the drawn nozzles, the twin afterburner plumes, and the
  alternating engine trail (`player.trailSide` in `updPlayer`) — change those together.
  Lengthwise the nozzle circle sits at x=-24.5 while plumes/trail root at x=-25
  (deliberate: plume tucked behind the nozzle lip). Guns are independent — bullets
  spawn at nose offset 28 in `fireGun`, flash draws at x=28–30 in `drawPlayer`.
- Camera lead is the `CAM_LEAD` constant. Spawn radii in `spawnEnemy`/`spawnBoss` add it,
  so enemies always enter from off-screen; hardcoding the lead again reintroduces
  enemies popping into view.

## Invariants worth not breaking

- `fireGun` **accumulates** `gunCd` (`+= 0.07`, floored at −0.07) instead of assigning it.
  Assigning made the fire rate frame-rate dependent (42% spread 30→240fps).
- The afterburner uses a latch (`G.burnOut`), not `G.burn > 0`. A bare test relights the
  burner every frame the reserve ticks above zero → stuttering thrust and a strobing plume.
- The boss bonus is awarded in `damageHardpoint` at the kill, not when the death animation
  ends — `update` early-returns on `gameover`, so a player who dies during it lost the 1500.
- `frame()` wraps update/render in try/catch: an uncaught throw would freeze the game
  permanently for a deployed player with no console.
- The arc enemy pattern needs its periodic `arcPass` nose-on sweep; a pure orbit can never
  satisfy the 0.35 rad firing cone, which left a third of every wave unable to shoot.

## Feel-tuning constants (all in index.html)

- Player: speed 240 / boost 430, turn 2.7 rad/s (`updPlayer`)
- Afterburner: ~4s of burn, ~9s refill, relights at 35% (`G.burn` / `G.burnOut`)
- Afterburner vapor: ONE soft white band across the wings (not around the whole jet) while
  the burner feeds thrust. `G.vapor` (0..1) eases in/out in `updPlayer`; drawn in `drawPlayer`
  before the sprite (so the airframe stays on top) and outside the bank-squash. No sound.
- Guns: 0.07s interval, 26px hitbox, aim-assist 3.4 rad/s bend (`fireGun`/`assistSteer`)
- Missiles: 1.5s cooldown, turn 4.8, max 980 (`tryFireMissile`/`updMissiles`)
- Lock: hardens at 0.6s (`lockHardened`, beep cadence in `updAudioCues`)
- Waves: `startWave` — count 3+n capped 11, enemy hp 18+3·wave

## Status

Finished and live. Single file, no dependencies; the only storage is the best score in `localStorage`.

The only network request is Vercel's visitor counter, the two small `<script>` tags after the game
script at the end of `index.html` (no cookies). It works only on the Vercel site. On GitHub Pages or
in a local file the request fails and the game runs as normal. Results: Vercel dashboard, Analytics.

There is no test suite in the repo. To check game logic without a browser, take the `<script>` out
of `index.html` and run it in Node's `vm` with a stubbed canvas, then call `update(1/60)` in a loop.
Done that way in July 2026: a 10-minute bot run to wave 38 with no NaN and bounded object pools, 60
clean restarts, and the same fire rate from 24 to 240 fps.

Possible next steps: gamepad support, more boss variety, per-wave enemy HP cap
(currently uncapped, which is what eventually ends long runs).
