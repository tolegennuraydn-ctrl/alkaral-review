# Proof on a copy — AL KARAL · format «proverb-calm» · sample made from Reel 2026-11-28b

Made 11 Dec 2026 by the audit job FIX2 «look-al-karal». **The approved piece was not touched**: its final render plan and its voice
lines were read, the voice lines were copied into a work folder (git-ignored), and everything was built there. Nothing was generated
(no AI picture, no new voice), nothing paid, nothing posted. This copy is for Nur's eyes — not for the review page.

- Before = the approved video `clients/al-karal/months/2026-11/produced/2026-11-28b/` (read out of git).
- After = the same piece built the way a NEW Reel is built from 12 Dec 2026: `clients/al-karal/formats/apply.py` → the edit pass
  `engine/production/polish.py` → the repo's own template `engine/video/render.mjs` (**the approved text look**: the same type, sizes,
  colours and word-by-word captions as every approved Reel). Tool: `build_proof.py make 2026-11 2026-11-28b proverb-calm`.
- Same in both: every spoken word (the approved voice files, byte for byte), every word on screen, the caption, the library music track,
  the WhatsApp line. 

## What the format changes

- **Opening:** the proverb stands alone, centred, over one very wide shot of the paddock with a lot of sky (before: as a headline in the corner over a close shot).
- **Calm cuts on the sentence:** the approved edit held three clips for 6.3–7.5 s each; now 9 real clips of 2.1–3.9 s, none twice.
- **The picture follows the words:** the man pouring from a jug at the horse's feed under «күніне бір рет жемге немесе суға қосасыз».
- **Product picture:** the pasted canister picture is gone (real canisters in 5 of 9 shots). The clip in which a horse knocks the canister over is no longer used.
- Ending: the animated card, as approved (this format's first ending).

## Numbers (both measured the same way; `measurements.json`)

| | Before (approved) | After (copy) |
|---|---|---|
| Length | 34.34 s | 34.13 s |
| Pictures (runs on one source) | 5 | 9 |
| Longest run on ONE source (edit plan) | **7.51 s** | **3.88 s** |
| Runs over 4.0 s / under 2.0 s | 3 / 0 | 0 / 0 |
| Run lengths, s | 3.26, 2.74, 7.36, 7.51, 6.32 | 3.25, 2.73, 3.47, 3.88, 3.05, 2.12, 2.12, 3.21, 3.16 |
| Real footage, share of the scene seconds | 27.19 of 27.19 s (1.0) | 26.99 of 26.99 s (1.0) |
| Product picture pasted over a scene | 1 | 0 |
| Cuts found by ffmpeg scene detection (0.25) | 11: 3.27 6.0 8.47 10.9 13.37 15.87 18.37 20.87 24.03 27.2 33.87 | 8: 3.27 5.97 9.43 13.33 16.4 18.5 20.63 27.0 |
| Longest stretch between detected cuts | 6.67 s | 7.13 s |
| Blank frames at the end | 0 | 0 |
| Longest frozen picture (freezedetect 0.5 s) | 0.0 s | 0.0 s |
| Ending | price, 6.67 s = 20 % of the piece | price, 7.14 s = 21 % of the piece |
| Text blocks on screen / longest headline | 10 / 70 characters | 10 / 70 characters |
| Pauses between lines, s | 0.45, 0.45, 0.45, 0.45, 0.53 | 0.44, 0.44, 0.5, 0.5, 0.6 |
| Sound accents | 18 | 17 |
| Loudness | -14.0 LUFS | -13.1 LUFS |

Sound was measured, not heard.

## What the frames show (1 frame per second, both sheets opened and looked at)

Before (`before-sheet.jpg`): the proverb as a corner headline; two clips of 7 s under the product line and the check list; the grey horse tipping the canister over; the card.

After (`after-sheet.jpg`): 0–3 s the wide paddock, trees and sky with «Мал баққанға бітеді» in the middle; 3–6 s horses at the rail; 6–13 s the man with the jug and the horse in the stable; 13–20 s the row of horses at the blue fence under the check list; 21–26 s the grey horse at the rail under the course line; 27–34 s the animated card with the set price. Text look as approved.

## Not better, or not fixed — read before judging

1. The proverb is lime on a bright sky at 0–2 s: readable on the sheet, but weaker than white would be (the lime comes from the piece's own emphasis marks).
2. The check-list block got shots of 3.05, 2.12 and 2.12 s: inside the client's 2–4 s, but shorter than this format's calm 3 s.
3. The headline of 21–26 s is four lines long («Курс — 2 айдан · 450 кг жылқыға күніне ≈270 ₸ (нұсқаулық бойынша есеп)») and covers the upper third. It is the piece's approved text; not shortened.
4. Summer footage; the same stable man as in the real-cut sample (the bank has two clips of him).
5. The ending card is 21 % of the piece, as before.

## Verdict

**KEPT.** Clearly better on the measured points: pictures 5 → 9, longest picture 7.51 → 3.88 s, pictures over 4 s: 3 → 0, pasted product pictures 1 → 0, three different pause lengths instead of two. No order broken.

## Files

- here (committed): `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `measurements.json`, `edit-plan.json` (which real clip carries which seconds)
- not in the engine repo: `side-by-side.mp4` (before left, after right, 808×720, with the after's sound)

## Where Nur can open it (public addresses, in a folder nothing links to)

- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-28b/side-by-side.mp4
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-28b/before-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-28b/after-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-28b/proof.md
