# Proof on a copy — AL KARAL · format «factory-steps» · sample made from Reel 2026-11-13

Made 11 Dec 2026 by the audit job FIX2 «look-al-karal». **The approved piece was not touched**: its final render plan and its voice
lines were read, the voice lines were copied into a work folder (git-ignored), and everything was built there. Nothing was generated
(no AI picture, no new voice), nothing paid, nothing posted. This copy is for Nur's eyes — not for the review page.

- Before = the approved video `clients/al-karal/months/2026-11/produced/2026-11-13/` (read out of git).
- After = the same piece built the way a NEW Reel is built from 12 Dec 2026: `clients/al-karal/formats/apply.py` → the edit pass
  `engine/production/polish.py` → the repo's own template `engine/video/render.mjs` (**the approved text look**: the same type, sizes,
  colours and word-by-word captions as every approved Reel). Tool: `build_proof.py make 2026-11 2026-11-13 factory-steps`.
- Same in both: every spoken word (the approved voice files, byte for byte), every word on screen, the caption, the library music track,
  the WhatsApp line. Added, as `make_reel` does for every Reel made today: the WhatsApp line on the closing screen (order O-001) — the approved video of 13 Nov ended without it.

## What the format changes

- **Real material first.** The approved video showed four generated scenes (a drone over the steppe, earth layers, a canister composite, horses on a pasture). Now every scene is the client's own plant, in the order of the process: laboratory flask → dry humate into the tank → filling line → canisters on the conveyor → a worker with labelled canisters → the labelling machine → the delivery truck at the plant. 10 clips, none ever used before.
- **Opening:** headline at once and a progress rail above it, one bar per step. **Ending:** the closing words over the real delivery truck instead of the drawn card.
- **Cuts on the sentence:** 4.8–7.1 s per generated scene → 2.0–3.6 s per real shot.
- **Product picture:** the pasted four-canister picture is gone; real canisters are in the shots.
- **Last screen:** 12 blank green frames → 0.

## Numbers (both measured the same way; `measurements.json`)

| | Before (approved) | After (copy) |
|---|---|---|
| Length | 27.9 s | 25.54 s |
| Pictures (runs on one source) | 4 | 10 |
| Longest run on ONE source (edit plan) | **7.05 s** | **3.56 s** |
| Runs over 4.0 s / under 2.0 s | 4 / 0 | 0 / 0 |
| Run lengths, s | 5.09, 6.29, 7.05, 4.77 | 2.24, 2.24, 2.91, 2.8, 3.03, 3.56, 2.04, 2.04, 2.14, 2.14 |
| Real footage, share of the scene seconds | 0.0 of 23.2 s (0.0) | 25.14 of 25.14 s (1.0) |
| Product picture pasted over a scene | 1 | 0 |
| Cuts found by ffmpeg scene detection (0.25) | 5: 5.1 11.37 18.43 23.2 27.5 | 9: 2.23 4.47 7.37 10.2 13.23 16.77 18.8 20.87 23.0 |
| Longest stretch between detected cuts | 7.06 s | 3.54 s |
| Blank frames at the end | 12 | 0 |
| Longest frozen picture (freezedetect 0.5 s) | 0.57 s | 0.0 s |
| Ending | price, 4.29 s = 15 % of the piece | cta_footage, 4.68 s = 18 % of the piece |
| Text blocks on screen / longest headline | 6 / 47 characters | 6 / 47 characters |
| Pauses between lines, s | 1.07, 0.97, 0.97, 1.14 | 0.44, 0.44, 0.44, 0.54 |
| Sound accents | 0 | 14 |
| Loudness | -14.8 LUFS | -14.5 LUFS |

Sound was measured, not heard.

## What the frames show (1 frame per second, both sheets opened and looked at)

Before (the approved video; its sheet is `before-sheet.jpg`): four long generated scenes and a card. Nothing in it is the client's real plant, although the sentence says «Алматыдағы өз зауытымызда».

After (`after-sheet.jpg`): 0–4 s a laboratory flask and a dish of dark humate under «Бұл канистрдің ішінде не бар?»; 4–10 s a worker in an AL KARAL jacket pours the raw material into a steel tank, steam rises; 10–16 s the filling nozzles and full canisters on the conveyor under «Алматыдағы өз зауытымыз»; 17–20 s a worker in the green AL KARAL vest and a canister leaving the labelling machine with its label under «Шикізаттан жапсырмаға дейін — бәрі қазақстандық»; 21–25 s the branded truck in front of the white-and-green plant with «from nature to nature», «Жазылыңыз» and the WhatsApp line. The rail above the headline fills step by step.

## Not better, or not fixed — read before judging

1. At 0–4 s the flask shot answers «what is inside» only loosely: it is a laboratory test, not the inside of a canister.
2. The closing text sits over the truck's cab at 21–22 s; readable, not clean air.
3. Horizontal clips are cut to a 9:16 window; in two shots the worker is close to the frame edge.
4. Workers are seen from behind or from the side; one face is visible in profile at 17–18 s. They are the client's own staff in the client's own bank.
5. All four pauses are equal again (every line ends with a full stop).
6. The winter light of the plant is grey; nothing was colour-corrected.

## Verdict

**KEPT.** Clearly better on the measured points: real footage 0 → 100 % of the scene seconds, pictures 4 → 10, longest picture 7.05 → 3.56 s, pictures over 4 s: 4 → 0, pasted product pictures 1 → 0, blank end frames 12 → 0. No order broken. This is the first time the client's real plant is on screen.

## Files

- here (committed): `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `measurements.json`, `edit-plan.json` (which real clip carries which seconds)
- not in the engine repo: `side-by-side.mp4` (before left, after right, 808×720, with the after's sound)

## Where Nur can open it (public addresses, in a folder nothing links to)

- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-13/side-by-side.mp4
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-13/before-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-13/after-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-13/proof.md
