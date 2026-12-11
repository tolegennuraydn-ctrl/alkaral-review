# Proof on a copy — AL KARAL · format «count-card» · sample made from Reel 2026-11-11

Made 11 Dec 2026 by the audit job FIX2 «look-al-karal». **The approved piece was not touched**: its final render plan and its voice
lines were read, the voice lines were copied into a work folder (git-ignored), and everything was built there. Nothing was generated
(no AI picture, no new voice), nothing paid, nothing posted. This copy is for Nur's eyes — not for the review page.

- Before = the approved video `clients/al-karal/months/2026-11/produced/2026-11-11/` (read out of git).
- After = the same piece built the way a NEW Reel is built from 12 Dec 2026: `clients/al-karal/formats/apply.py` → the edit pass
  `engine/production/polish.py` → the repo's own template `engine/video/render.mjs` (**the approved text look**: the same type, sizes,
  colours and word-by-word captions as every approved Reel). Tool: `build_proof.py make 2026-11 2026-11-11 count-card`.
- Same in both: every spoken word (the approved voice files, byte for byte), every word on screen, the caption, the library music track,
  the WhatsApp line. 

## What the format changes

- **No generated farm behind the numbers.** The approved video counted «60 мл», «83 дня», «≈120 ₸» over generated feedlot scenes with a generated man. Now the same numbers are counted over the client's own footage of the product being filled, capped and labelled, darkened so the type reads; no face and no logo under a number.
- **Opening:** the question in large type from the first frame. **Ending:** the same set, terms, Kaspi button and WhatsApp line over real footage (the delivery truck first) instead of a flat green card that stood for 12.2 s.
- **Cuts:** 4.9–5.3 s per generated scene → 2.0–3.4 s per real shot (14 shots).
- **Last screen:** 12 blank green frames → 0.

## Numbers (both measured the same way; `measurements.json`)

| | Before (approved) | After (copy) |
|---|---|---|
| Length | 36.43 s | 32.94 s |
| Pictures (runs on one source) | 5 | 14 |
| Longest run on ONE source (edit plan) | **5.25 s** | **3.41 s** |
| Runs over 4.0 s / under 2.0 s | 4 / 0 | 0 / 0 |
| Run lengths, s | 4.89, 4.97, 5.25, 5.13, 3.53 | 2.29, 2.07, 2.25, 2, 2.24, 2.11, 2.17, 2.24, 2.62, 2.92, 2.06, 3.41, 2.16, 2 |
| Real footage, share of the scene seconds | 0.0 of 23.77 s (0.0) | 32.54 of 32.54 s (1.0) |
| Product picture pasted over a scene | 1 | 0 |
| Cuts found by ffmpeg scene detection (0.25) | 6: 4.9 9.87 15.1 20.23 23.77 36.03 | 12: 2.3 4.37 6.63 8.6 10.83 12.97 15.13 20.0 22.93 24.97 28.4 30.57 |
| Longest stretch between detected cuts | 12.26 s | 4.87 s |
| Blank frames at the end | 12 | 0 |
| Longest frozen picture (freezedetect 0.5 s) | 0.0 s | 0.0 s |
| Ending | price, 12.25 s = 34 % of the piece | cta_footage, 12.95 s = 39 % of the piece |
| Text blocks on screen / longest headline | 6 / 33 characters | 6 / 27 characters |
| Pauses between lines, s | 0.98, 1.05, 1.25, 1.08, 1.25 | 0.34, 0.34, 0.34, 0.34, 0.44 |
| Sound accents | 9 | 32 |
| Loudness | -14.3 LUFS | -14.5 LUFS |

Sound was measured, not heard.

## What the frames show (1 frame per second, both sheets opened and looked at)

Before (`before-sheet.jpg`): a generated winter feedlot, a generated man feeding cattle under «60 мл», another generated man under «83 дня», a generated bull under «≈120 ₸», a canister picture pasted beside a bull, then 12 s of flat green card.

After (`after-sheet.jpg`): white canisters on the conveyor under the question; the filling nozzles under «60 мл»; the capping machine under «83 дня»; the bottling line and the tanks under «≈120 ₸»; the tank hall under «Курс — от 2 месяцев»; then the truck at the plant, the tanks and a control panel under the set, the terms and the green button. Everything on screen is real. The numbers are readable in every frame of the sheet.

## Not better, or not fixed — read before judging

1. **The picture does not show what the sentence says.** The sentence is about one bull's daily dose; the picture is the plant. It is honest and real, but it is a backdrop, not an illustration. The client has no real cattle footage.
2. **It is dark.** The backdrop is dimmed to 28 % so that the lime numbers read; the piece looks heavier than the other formats.
3. The ending is still 39 % of the piece (12.9 of 32.9 s; before 34 %): the closing line itself is 12 s of speech. No order sets a limit, and the words were not touched (question for Nur).
4. At 28–30 s the green lamp of a control panel shines beside the button; at 31–32 s a worker's back is behind the text.
5. The truck's number plate is readable at 20–22 s (the client's own truck, the client's own footage).
6. Eight of the fourteen shots are not canisters (tanks, the hall, a control panel, the truck): the bank has six clean shots of canisters on the line.
7. Sound accents: 32 in 33 s (ticks while each number counts, a soft whoosh on each cut) against 9 in the approved file. Measured, not heard; if it is too busy the whoosh on cuts inside a block can be dropped.

## Verdict

**KEPT, with limits.** Better on the measured points: real footage 0 → 100 %, generated people on screen 2 scenes → 0, pictures 5 → 14, longest picture 5.25 → 3.41 s, blank end frames 12 → 0. Not better: the picture is a backdrop and the frame is dark (limits 1–2). If Nur finds it too dark or too far from the farm, this format is switched off with one line (`formats.json`: remove «count-card») and such pieces fall back to the old template.

## Files

- here (committed): `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `measurements.json`, `edit-plan.json` (which real clip carries which seconds)
- not in the engine repo: `side-by-side.mp4` (before left, after right, 808×720, with the after's sound)

## Where Nur can open it (public addresses, in a folder nothing links to)

- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-11/side-by-side.mp4
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-11/before-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-11/after-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-11/proof.md
