# Fog Tonight — WebGAL Draft

Playable draft of ENGL 2060 Paper 3, built from script v0.4
(`../files/FOG-TONIGHT-SCRIPT-v0.4.md`) and the project's own assets.
Engine: WebGAL 4.6.7 (web build).

## How to open it

The game must be served over HTTP (browsers block the engine's file
loading from `file://`). From this folder:

```bash
cd ~/workspace/goals/fog-tonight/webgal-draft
python3 -m http.server 8321
```

Then open http://localhost:8321/ in Chrome / Edge / Firefox.

Flow: click once to pass the press-to-start screen, pick a language,
click START. Click (or press Space) to advance dialogue; choices
appear as buttons.

## Scenes

| File | Content |
| --- | --- |
| `game/scene/start.txt` | Variable init (`stay_bias=0`, `chosen_item=poster`, `final_city=beijing`) + title intro |
| `game/scene/ch1.txt` | Chapter 1 Encounter — choice: stay Beijing / stay Tokyo (sets `stay_bias`) |
| `game/scene/ch2.txt` | Chapter 2 Interruption — choice: stay with Kubo / back to Beijing (sets `stay_bias`) |
| `game/scene/ch3.txt` | Chapter 3 The Message — `stay_bias` conditionals + keepsake choice (`poster` / `cassette` / `strap`) |
| `game/scene/ch4.txt` | Chapter 4 The Show — `chosen_item` conditionals + `playVideo` of the Chapter 4 MV + finale-city choice (`beijing` / `tokyo`) |
| `game/scene/epilogue.txt` | Epilogue Next Autumn — `final_city` + `chosen_item` conditionals, ends with `Record 06 ends.` |

Narrator for all `[I]` lines: `Dousha` (the cat's Beijing name, used
throughout; in Tokyo he is called Anko by the other characters).

## Assets used (copies — originals untouched in `../files/`)

- Backgrounds (`game/background/`): `bg-entrance-beijing`, `bg-entrance-tokyo`,
  `bg-backstage-beijing`, `bg-crack-tape-ground`, `bg-venue-warm-anime`,
  `bg-venue-blue-anime`, `ch4-split-screen` (also the title image),
  `keepsake-seam-closeup`, `cat-piano-box`, `band-vocalist-closeup`.
- Figures (`game/figure/`): `sumi-final-v7`, `sumi-stool-singing`,
  `kubo-final-v3`, `old-zhou-final-v6`, `honoka-final-v3`,
  `xiaomeng-final-v4`, `running-late-band-final-v2`,
  `audience-silhouettes-final`, `cat-on-speaker`.
- Video (`game/video/`): `fog-tonight-mv-anime-v7.mp4` (Chapter 4 climax).

## Known draft limitations

- No BGM / sound effects yet (title music is the WebGAL default).
- No voice lines.
- The cat figure (`cat-on-speaker`) is shown small in Chapter 1 via a
  scale transform; check it still reads well.
- `playVideo` in Chapter 4 plays the 10-second MV, then continues.

## Verification

See `VERIFICATION.md` for the headless-browser test log.
