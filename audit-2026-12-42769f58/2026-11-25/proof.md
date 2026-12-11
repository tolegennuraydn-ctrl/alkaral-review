# Proof on a copy — AL KARAL · format «real-cut» · sample made from Reel 2026-11-25

Made 11 Dec 2026 by the audit job FIX2 «look-al-karal». **The approved piece was not touched**: its final render plan and its voice
lines were read, the voice lines were copied into a work folder (git-ignored), and everything was built there. Nothing was generated
(no AI picture, no new voice), nothing paid, nothing posted. This copy is for Nur's eyes — not for the review page.

- Before = the approved video `clients/al-karal/months/2026-11/produced/2026-11-25/` (read out of git).
- After = the same piece built the way a NEW Reel is built from 12 Dec 2026: `clients/al-karal/formats/apply.py` → the edit pass
  `engine/production/polish.py` → the repo's own template `engine/video/render.mjs` (**the approved text look**: the same type, sizes,
  colours and word-by-word captions as every approved Reel). Tool: `build_proof.py make 2026-11 2026-11-25 real-cut`.
- Same in both: every spoken word (the approved voice files, byte for byte), every word on screen, the caption, the library music track,
  the WhatsApp line. One thing is added that the approved video did not have: nothing. One thing is gone: the pasted canister picture (the real canister is in the shots).

## What the format changes

- **Real material first.** Every scene is one of the client's own horse clips, picked by what the sentence says (the man pouring from a jug into the horse's feed stands under «күніне бір рет жемге немесе суға қосасыз»). 10 clips, none twice; 7 of them had never been used.
- **Cuts on the sentence.** The approved edit held one clip per spoken line (4.3–4.8 s, with zoom jumps inside). Now a line is cut where it turns (a comma, a pause, the start of a word): animal shots 2.0–2.96 s.
- **Opening:** the wide paddock runs clean for 0.7 s, then the headline lands on the sky. **Ending:** the same WhatsApp button and words over a real shot of the canister standing in the grass instead of the drawn green card.
- **Product picture:** the flat canister picture that lay over the horses in two blocks is gone; the real canister stands in 7 of the 10 shots.
- **Last screen:** 12 blank green frames → 0.

## Numbers (both measured the same way; `measurements.json`)

| | Before (approved) | After (copy) |
|---|---|---|
| Length | 27.43 s | 27.57 s |
| Pictures (runs on one source) | 5 | 10 |
| Longest run on ONE source (edit plan) | **4.83 s** | **5.77 s** |
| Runs over 4.0 s / under 2.0 s | 4 / 0 | 1 / 0 |
| Run lengths, s | 2.97, 4.29, 4.55, 4.83, 4.66 | 2.96, 2.31, 2, 2.32, 2.26, 2.56, 2.29, 2.47, 2.21, 5.77 |
| Real footage, share of the scene seconds | 21.3 of 21.3 s (1.0) | 27.15 of 27.15 s (1.0) |
| Product picture pasted over a scene | 2 | 0 |
| Cuts found by ffmpeg scene detection (0.25) | 8: 2.97 5.1 7.27 9.53 11.8 16.63 21.3 27.03 | 10: 2.97 5.27 7.27 9.6 9.63 11.87 14.43 16.7 19.17 21.37 |
| Longest stretch between detected cuts | 5.73 s | 6.2 s |
| Blank frames at the end | 12 | 0 |
| Longest frozen picture (freezedetect 0.5 s) | 0.0 s | 0.0 s |
| Ending | price, 5.73 s = 21 % of the piece | cta_footage, 6.17 s = 22 % of the piece |
| Text blocks on screen / longest headline | 7 / 35 characters | 7 / 35 characters |
| Pauses between lines, s | 0.32, 0.32, 0.32, 0.32, 0.4 | 0.34, 0.34, 0.34, 0.34, 0.44 |
| Sound accents | 17 | 17 |
| Loudness | -14.5 LUFS | -15.1 LUFS |

Sound was measured, not heard.

## What the frames show (1 frame per second, both sheets opened and looked at)

Before (`before-sheet.jpg`): five pictures in 27 s. 3–6 s one close shot of horses at the canister; 7–11 s and 17–20 s a large flat canister picture hangs over the horses' bodies; 12–16 s the grey horse tips the canister over and it lies on the ground under the check list; 21–26 s the green card.

After (`after-sheet.jpg`): wide paddock with the herd (headline on the sky) → horses at the rail → the row at the blue fence → the real canister large in front of a horse → the grey horse at the rail → the row at the fence under the check list → the man with the jug at the horse's feed → the canister in the grass with the green button. No picture repeats. The text looks exactly as in the approved video (same template).

## Not better, or not fixed — read before judging

1. It is still summer footage in a piece about a horse that is «not as lively as before»; all horse clips come from one or two summer days. More variety needs new footage, which is not asked for.
2. The closing shot (the canister in the grass, 5.8 s) is one picture longer than 4 s. It has no animal in it and carries the call, so it was left whole; the client's 2–4 s rule is about animal shots.
3. In 3–4 s and 12–16 s the headline or the check list lies over horses' backs and heads (not over a person). The picker prefers shots with sky under a headline but the bank has few.
4. Pauses: 0.34 s after every line and 0.44 s before the call (before: 0.32 and 0.40). Every line of this piece ends with a full stop, so the punctuation rule gives almost equal pauses here. The difference shows only in pieces with questions, colons and dashes.
5. The man in the stable is a real person from the client's own bank; nobody was asked whether he may appear (the folder was given by Dana with «Бери отсюда ТАКЖЕ новые добавленные фото и видео»).
6. Loudness of the copy is −15.1 LUFS (the template's own one-pass mix); in production `music.py` measures and re-mixes to −14.

## Verdict

**KEPT.** Clearly better on the measured points: pictures 5 → 10, longest animal shot 4.83 → 2.96 s, animal shots over 4 s: 4 → 0, pasted product pictures 2 → 0, blank end frames 12 → 0; real share stays 100 %. No order broken: voice, words, caption, text look, WhatsApp line untouched.

## Files

- here (committed): `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `measurements.json`, `edit-plan.json` (which real clip carries which seconds)
- not in the engine repo: `side-by-side.mp4` (before left, after right, 808×720, with the after's sound)

## Where Nur can open it (public addresses, in a folder nothing links to)

- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-25/side-by-side.mp4
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-25/before-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-25/after-sheet.jpg
- https://tolegennuraydn-ctrl.github.io/alkaral-review/audit-2026-12-42769f58/2026-11-25/proof.md
