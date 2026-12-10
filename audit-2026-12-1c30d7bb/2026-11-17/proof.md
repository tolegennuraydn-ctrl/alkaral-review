# Proof on a copy — AL KARAL · Reel 2026-11-17 «Неге 2 ай?» (AI presenter, Kazakh)

Made 10 Dec 2026 by the audit fix job. **The approved piece was not touched**: everything was read out of git into a work folder
outside the repo; nothing under `clients/al-karal/months/` was written. This copy is for Nur's eyes only — not for the review page,
not for posting. Nothing was generated (no AI picture, no new voice), nothing paid.

- Before = `clients/al-karal/months/2026-11/produced/2026-11-17/2026-11-17-music.mp4` (sha256 `f0006af3…`). The approval lock
  `2026-11-17.approved.json` (sha256 `9797bced…`) is the hash of the file without music, `2026-11-17.mp4` — checked, it matches;
  the `-music` file is that video plus the music bed, the one thing allowed after approval.
- After = `after.mp4`, made by `recut.py` in this folder (ffmpeg + libass). **Sound: the approved sound track is stream-copied**
  (`-c:a copy`), md5 of the audio stream identical before and after (`cb7eaef551b1c6f1e8aea9ea55073f8d`). So voice, words, pauses,
  music and sound accents are exactly the approved ones. Picture: re-encoded (x264, crf 18), 1080×1920, 30 fps, 1 141 frames, same as before.
- Words on screen: the six titles word for word as in `2026-11-17.spec.json`, the WhatsApp line, and the same 62 caption words at the
  same word times (spec «captions»). The caption is not part of this proof and is unchanged.
- AI label: none added on screen. CLIENT.md §6 as it stands (Nur, 5 Nov 2026) orders Instagram's own AI label at posting and **no**
  on-screen text or caption note. (The job note asked for an on-screen label; that is a question for Nur, not something to add here.)

## What was changed (only these four points)

| | Before (approved) | After (copy) |
|---|---|---|
| (a) animal shots | 4.0–14.9 s is ONE clip (IMG_1586) for 10.91 s, «cut» only by zoom jumps; 22.7–30.5 s is one clip (IMG_1542) for 7.82 s | every horse shot is its own real clip of the client, 2.10–2.73 s; 9 clips, none used twice |
| (b) last frame | last 12 frames (0.40 s) are plain green | picture to the last frame (presenter, title and WhatsApp line still on); 0 blank frames |
| (c) canister picture | pasted PNG 529 px high in the middle-right of the frame for the whole 10.9 s, its lower edge on the horses | 300 px high, in the sky at the right, only during the one wide shot that has no real canister in it (3.99–6.7 s); the other shots show the client's real canister standing in the paddock |
| (d) titles and faces | presenter shots: the title lies across his hair and forehead (0–1.3 s, 14.9–20.6 s, 30.5–37.6 s); 20.6–22.7 s: across two horses' faces | presenter framed slightly lower (picture enlarged 1.08× / 1.20× from the top edge), title above his hair, smaller, white, soft shadow, no box; cover shot and one more shot swapped for clips whose top is trees/sky |

Source clips (client's Drive bank «AL KARAL SMM_2026», folder «Исходники_Лошади», titles as in `clients/al-karal/footage/drive_bank.csv`;
downloaded to the work folder with the same link logic as `engine/assets/drive_bank.py`, not kept in the repo):
IMG_1509 (as approved) · IMG_1586 (as approved, now 2.73 s) · IMG_1591 · IMG_1592 · IMG_5423 · IMG_1520 (replaces IMG_1550 as the cover
over his closed mouth) · IMG_1542 (as approved, now 2.61 s) · IMG_1521 · IMG_5422. Presenter: the piece's own `b0/b3/b5-presenter-cut.mp4`, same in/out points as the spec.

## Numbers (both files measured by `measure.py`, same settings; full output in `measurements.json`)

| | Before | After |
|---|---|---|
| Length | 38.03 s | 38.03 s |
| Cuts found by ffmpeg scene detection, threshold 0.25 | 11: 1.27 4.00 14.90 17.77 20.60 22.70 25.30 27.90 30.53 33.50 37.63 | 11: 1.27 4.00 12.17 14.90 17.77 20.60 22.70 25.30 27.90 30.53 33.50 |
| Longest «shot» by that detector | 10.90 s | 8.17 s — **the detector misses two real cuts** (6.72 s and 9.45 s: three clips with the same sky and grass). At threshold 0.10 it finds them, but then it also counts the zoom jumps of the before file, so it cannot tell a zoom from a new clip |
| Longest run on ONE animal clip (from the edit lists: spec.json / recut.py) | **10.91 s** (IMG_1586); second 7.82 s (IMG_1542) | **2.73 s** |
| Animal shots over 4.0 s | 2 | 0 |
| Longest presenter shot | 4.13 s | 4.53 s (same clip; its last 0.40 s is the held last frame) |
| Blank frames at the end | 12 (0.40 s, 1.1 % of the length) | 0 |
| Ending card share | no separate ending card in this piece (it ends on the presenter with the WhatsApp line); only the 0.40 s green tail | none |
| Held still picture | none found (freezedetect 0.3 s) | the last 0.40 s is the presenter's last frame held (his clip ends at 37.62 s); freezedetect at 0.2 s finds it |
| Title lines on screen | 13 (1+2+3+2+2+3) + WhatsApp line | 13 + WhatsApp line (same words) |
| Caption words | 62 | 62, same times |
| Voice pauses | from the spec: between lines 0.32 0.47 0.30 0.32 0.40 s; silencedetect (−35 dB, 0.25 s) finds none because the music bed fills them | identical — the sound stream is the same bytes |

Sound was measured, not heard.

## What the frames show (1 frame per second, both sheets opened and looked at)

Before (`before-sheet.jpg`): 4–14 s the same wide paddock with a large flat canister picture hanging in the air; at 5–9 s its lower
edge sits on the horses. 23–30 s one horse nosing a canister, same view for 8 s. Titles run over the presenter's hair/forehead in all
three of his shots. 21–22 s the title lies over two horses' faces. The last 0.4 s is a plain green screen.

After (`after-sheet.jpg`): the middle now moves — wide paddock, a grey horse grazing, mare with foal, a grey horse at a rail; then
horses at the blue fence, the horse with the canister, horses at the fence again, the grey horse at the rail. The presenter's face is
clear in all three shots; the video ends on him with the contact line.

**What is not better, or worse — to be read before judging:**
1. **Text rendering is different from the template.** Titles and captions were redrawn with libass, not with the engine's Remotion
   template (not installed here; installing it would mean downloading code). Captions are a lighter weight (SemiBold look) and sit a
   little differently; the title shadow is softer; the WhatsApp line is a plain white rectangle, not the rounded pill. This is a
   difference of the proof tool, not an improvement. A real fix would be made in the template.
2. **Two pairs of shots look alike.** IMG_1591 and IMG_1592 are the same field, a few seconds apart (grey horse → mare and foal);
   IMG_1520 and IMG_1521 are the same blue fence with the same horses. They are separate real clips and real cuts, but a viewer may
   read each pair as one scene. The bank has 27 horse clips from one or two visits; more variety needs new footage from the client.
3. **A second canister with a cow on its label** stands in the grass in IMG_1591 (7–9 s) — a cattle canister in a horse Reel. It is the
   client's own footage; a person should decide whether that shot may be used.
4. Titles on the horse shots (not ordered to move) still lie over a horse's back at 12–14 s and close to a horse's ears at 25–27 s —
   not across a face, but not clean air either.
5. The presenter is framed lower and 8–20 % larger; with the title above his hair the top title now starts 140 px from the top edge
   (Instagram's own top area was not checked on a phone).
6. The last 0.40 s is a held frame of the presenter (he has finished speaking and is smiling) — not blank, but a still.
7. All of it is still summer footage in a December post, the AI presenter still reads as AI, and he still stands in a calf barn while
   talking about horses — none of that was in scope, none of it is fixed.
8. The last title is broken «…2 айға — / 2 канистр · Kaspi сілтемесі / профильде» instead of «…— 2 / канистр…» (the number stays with
   its word, playbook 26). Same words.

**Second look (the job's lead session opened both sheets as well):** agrees with the list above, and adds: at 12–13 s the title lies
over the grey horse's neck and withers and at 28–30 s it reaches the white horse's ears — on animals the titles are better than at
21–22 s before (two horses' faces under the text), but not clean. The canister picture at 4–6 s is small enough that it reads as a
sticker in the sky; whether a pasted canister is wanted at all is Nur's open question of 18 Nov.

## Verdict

| Point | Verdict |
|---|---|
| (a) no animal shot over 4 s | **kept** — 10.91 s → 2.73 s on one clip (edit list); the scene detector at 0.25 does not prove it (see above), the frames do |
| (b) last frame not blank | **kept** — 12 blank frames → 0 |
| (c) canister picture not over animals | **kept** — covers sky only, 2.7 s instead of 10.9 s; real canisters carry the product in the other shots |
| (d) no headline across a face | **kept** for the presenter and the cover shot; see note 4 for horse shots |
| As a finished video | **not ready to show a client**: text rendering (note 1) is below the approved template. The four changes are proven as edit decisions; to become real they have to be built into the production template as options for new pieces — not done in this job. |

No order was broken: approved voice, words and caption untouched; no price, delivery or instalment line shortened (this piece has
none on screen besides the Kaspi line, which is unchanged); real client footage only; no AI label change; nothing posted.

## Files
- here (committed): `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `recut.py`, `measure.py`, `measurements.json`
- not in the engine repo: `side-by-side.mp4` (before left, after right, 808×720, 7.5 MB, with the approved sound) and `after.mp4` (72 MB)

Commands: `python -I recut.py <work dir>` → `after.mp4`; `python measure.py` in the work dir → `measurements.json`; sheets:
`ffmpeg -i <file> -vf "fps=1,scale=180:320,drawtext=…,tile=10x4" -frames:v 1 -q:v 7 <sheet>.jpg`.
