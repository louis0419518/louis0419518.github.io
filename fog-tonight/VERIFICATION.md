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

---

# Visual staging pass (2026-12-02 ~15:10, script 5409-word version)

Problem fixed: speaker figures used to flash for a few lines and get
cleared mid-dialogue, leaving the stage empty. Rewrote all five scene
files so figures stay on stage: the cat is resident, speakers stay up
while they talk, and figures are only cleared on a location change
(with `changeBg`) or when a character leaves.

## Staging rules now in effect

- Cat narrator: free figure `-id=cat`, `-left`, scale 0.45, position
  offset `x:-250` (tucks it into the bottom-left corner, clear of the
  `-center` slot). Set once at the top of each chapter, never cleared
  mid-chapter. (Free figures survive `changeScene`, so the cat is
  effectively resident; the per-chapter re-assert is a no-op.)
- Speakers: positional `-center` / `-right` / `-right13` only (the cat
  owns the left side). Swap the file at the same slot to change who is
  there — never move a figure to a new slot without clearing the old
  one first, or it duplicates (verified: a position change without a
  prior `none` leaves the old figure on stage).
- Band (wide 4-person group): `-right` at 0.4 scale so it clears the
  `-center` figure. 0.6 was still overlapping the centre speaker.
- Props: only one added — `amber-work-light` (0.25 scale, `-id=worklight`,
  `-right`) in the Ch1 late-night desk-lamp scene. The other candidates
  (big-main-speaker, acoustic-guitar, backstage-curtain,
  bar-counter-ice-machine) were skipped: the speaker is already in the
  cat image, the guitar is in Sumi's tuning pose, and the curtain /
  ice machine are covered by the backgrounds.
- Poses used (new in `game/figure/`): sumi-tuning, sumi-dialogue-mirror,
  kubo-mixing-talk, kubo-dialogue-mirror, kubo-cable (not used in the end
  — dialogue-mirror covers Kubo's lines), old-zhou-crouch-cat (not used
  — no crouching moment in the final staging), running-late-band-live,
  honoka-dialogue-mirror, honoka-sorting, honoka-calendar,
  xiaomeng-dialogue-mirror (not used — xiaomeng-talk covers her lines),
  xiaomeng-talk, old-zhou-dialogue-mirror (not used — final-v6 covers
  his lines), old-zhou-mixing, amber-work-light.
- Dialogue synced to the 5409-word snapshot (2026-12-02 14:56): the five
  changed lines are in (GUITARIST "That's the one.", HONOKA "pitch
  black", Dousha/Anko "walk between them.", OLD ZHOU "dig out from back
  there?", SINGER "chord sheet two autumns ago?"). Old wording is gone
  (grep-verified). Plot, choices, variables, jumps, MV position
  untouched; `start.txt` untouched.

## Bug found and fixed during verification

- Free figures (`-id`) survive `changeScene`. The `amber-work-light`
  prop set in Ch1 late-night was still floating in Ch2/Ch3 (spotted in
  screenshots). Fixed by clearing it explicitly before the
  `changeScene:ch2.txt;` in ch1.txt (`changeFigure:none -id=worklight;`).

## Verification run (2026-12-02 ~15:15, test-v4.js)

- Full Beijing line played through: 4 choices taken (Beijing stay,
  stay with Kubo, poster keepsake, Beijing finale), Ch4 MV played
  (`<video>` detected), epilogue (Beijing) reached, game returned to
  the title screen (confirmed by screenshot, not by text detection —
  the title screen has no "Fog Tonight" text in the DOM).
- Console errors: none. Failed requests: only the two benign Live2D
  404s (`lib/live2d.min.js`, `lib/live2dcubismcore.min.js`).
- Screenshots confirm, scene by scene: cat resident far-left in every
  shot; Xiao Meng + band + cat in the Ch1 entrance (GUITARIST line
  "That's the one." visible); Kubo at the Tokyo entrance; Sumi tuning
  + Honoka on the Tokyo stage; Xiao Meng + Old Zhou in Ch2 ("Agent just
  called."); Kubo at the console for the ghost soundcheck; Kubo + Sumi
  in Ch3 Tokyo (poster branch); Sumi + band in the epilogue Beijing
  opening. No work light after Ch1. Band at 0.4 sits on the right
  without covering the centre speaker (one member's edge sits slightly
  behind the centre figure — reads as depth, not a glitch).
- Text-detection of the five new lines in the automated run caught only
  "pitch black" (the typewriter animation + repeated-word DOM text make
  automated line-matching unreliable); the lines are grep-confirmed in
  the scene files and "That's the one." is visible in a screenshot.
- Not re-verified in this pass: Tokyo stay, cassette/strap keepsakes,
  Tokyo finale (same code paths, not clicked through).
