# Verification Log — WebGAL Draft (2026-12-02)

Method: headless Chromium (Playwright build 1255) with SwiftShader
WebGL, driven over CDP by a Node script (`/tmp/wg-test/test.js`,
full run `test-full.js`). Served from this folder via
`python3 -m http.server 8321`.

## Full playthrough run (2026-12-02 ~06:54)

- Title screen renders (split-screen art as title background, START /
  CONTINUE / OPTIONS / LOAD / EXTRA / EXIT menu).
- Language select appears on first visit; picked English.
- START enters Chapter 1: intro card "Fog Tonight / Two basements.
  One cat. Three taps.", then "Chapter 01 · Encounter / Beijing ·
  Huí Shēng", then Dousha's first line.
- 134 dialogue lines observed across the run.
- All 4 choices taken and their branches executed:
  1. Ch1 — picked "Stay in Beijing beside Old Zhou's mixing desk"
     (stay_bias -1) → 1.1A → Chapter 2 reached.
  2. Ch2 — picked first option (stay with Kubo, stay_bias +1).
  3. Ch3 — keepsake choice shown with all 3 options (poster /
     cassette / strap); picked the first (poster).
  4. Ch4 — finale-city choice shown (Beijing / Tokyo); picked Beijing.
- Chapter 4 MV played: `<video>` element detected with
  `game/video/fog-tonight-mv-anime-v7.mp4`, duration 10.08 s,
  playing (`paused=false`).
- Epilogue reached (Beijing branch), game ran to `end;` and returned
  to the title screen, as expected.
- Console errors: none.
- Failed requests (all benign):
  - `404 /lib/live2d.min.js`, `404 /lib/live2dcubismcore.min.js`
    (optional Live2D libs, not used by this game).
  - 2× `net::ERR_ABORTED Media` (title BGM autoplay blocked in
    headless Chrome; plays normally after a real user gesture).

## Screenshots (from the test run)

- `/tmp/wg-test/02-title.png` — title screen
- `/tmp/wg-test/choice-0.png` — Ch1 choice
- `/tmp/wg-test/choice-1.png` — Ch2 choice
- `/tmp/wg-test/choice-2.png` — Ch3 keepsake choice
- `/tmp/wg-test/choice-3.png` — Ch4 finale choice
- `/tmp/wg-test/04-final.png` — title screen after completing the game

## Not verified in this run

- The other branches (Tokyo stay, cassette/strap keepsakes, Tokyo
  finale) — same code paths as the verified ones, but not clicked
  through. The `-when` conditionals for `stay_bias` and
  `chosen_item` were exercised only for the poster/Beijing path.
- The Chapter 1 cat figure (`cat-on-speaker` with a 0.45 scale
  transform) — included in the scene, not visually inspected.
- Real-browser audio (BGM) — headless blocks autoplay; fine in a
  normal browser after the first click.
