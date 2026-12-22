# OMIT3 — Children Helping Science build

Four-trial disclosure study (sad vs happy · sad vs fact · happy vs fact · preference vs fact), run
asynchronously on CHS as a jsPsych study. The task runs *inside* the CHS protocol, so every click is
in the CHS response data and the webcam recording covers the "Why?" answers. Design and counterbalancing
follow `../OMIT3_counterbalance_spec.md` and `../OMIT3_versions.csv`.

## What is in here

| path | what |
|---|---|
| `dist/chs_protocol.js` | **Paste this into the CHS study editor** (jsPsych study type). Self-contained: design table, scenes, custom plugin, consent, instructions, exit survey, debrief. |
| `dist/omit3_task.bundle.js` | The task alone (design + scenes + plugin), used by `index.html`. |
| `index.html` | Standalone test runner. Open from a web server (or GitHub Pages) with `?version=V3`, `&why=0` to skip Why?, `&remind=0` to skip the recap pages, `&shots=0` to skip the DV-page stills, `&dl=1` to download the CSV at the end. |
| `assets/` | Images (characters redrawn as kids on 20 Oct 2026 from a GPT sheet, shirt colour = the original alien's body colour; the Study 1 aliens are kept in `assets/characters_aliens/` and `assets/icons_aliens/` — copy them back over `characters/` and the four expression icons to revert): `characters/`, `icons/`, `bg/`, `frames/`, `layers/` (cloud, balloon, no-symbol), `narrator/` (6 mouth/eye frames). |
| `audio/` | Narration mp3s, one per narration unit (185 in use, plus 32 left over from the earlier memory-question design), **recorded** with ElevenLabs voice `tapn1QwocNXk3viVSowa` (stamped in `audio/.voice`). `audio/narration_script.csv` is the script and is rewritten by `build/build.py`, so an edited line in `design.py` cannot leave a stale line in it; `make_audio_elevenlabs.py` compares it against `audio/.texts.json` and re-records only what changed. |
| `design.json` | Generated: contents, trials, versions, narration texts. |
| `src/` | Sources: `omit3_task.js` (scenes + plugin + timeline), `chs_protocol_template.js`, `index_template.html`. |
| `build/` | `design.py` (single source of truth; reads `../OMIT3_versions.csv`), `build.py`, `make_audio.py`. |
| `test/` | `run_test.js`: headless Playwright run of one version, writes `test/out/data_Vn.csv` + screenshots. |

## Hosting

CHS loads stimuli from a public https URL. The protocol is built with
`BASE_URL = https://raw.githubusercontent.com/ashleyjthomas/OMIT3-CHS/main/`, so: create a public repo
`OMIT3-CHS` under the lab GitHub, push the contents of this folder (`assets/`, `audio/`, `dist/`, `index.html`
are what the study needs), and paste `dist/chs_protocol.js` into CHS. To host elsewhere, run
`python3 build/build.py https://your.host/path/` and re-paste. Enabling GitHub Pages on the repo also
gives a live test link (`https://ashleyjthomas.github.io/OMIT3-CHS/?version=V1`).

CHS plugins the protocol expects to be enabled for the study: `jsPsychFullscreen`, `jsPsychPreload`,
`jsPsychHtmlButtonResponse`, `jsPsychSurveyText`, `chsRecord` (VideoConfig, VideoConsent, StartRecord,
StopRecord), `chsSurvey` (ExitSurvey). The task's own plugin (`omit3-scene`) is defined inline.

## Session flow

fullscreen → video config → video consent → payment email → preload → two instruction pages → **start recording** →
welcome → practice (Sam; Quinn = best friend, Rowan = friend: ball → "Who is Sam better friends with?" (wording check; expected: best friend) → the two test sharing items themselves, ice cream cone and candy, worded exactly as the real ones and in this version's `dv_item_first` order) → star 1 → "Let's get started" →
4 trials in the version's order, each: intro → two establishing pages → classmate 1 (meets; what was not told, then what was told) → classmate 2 (same) →
four yes/no checks ("Did P tell C <content>?": higher-rung content for classmate 1 then 2, then the other content for classmate 1 then 2; corrected and re-asked if wrong, and "That's right!" after every correct answer) → better friends with? (+Why) → single ice cream cone → candy → star →
"All done" (Finish button returns to CHS) → **stop recording** → debrief → exit survey.

The debrief comes **before** the exit survey on purpose: `chsSurvey.ExitSurveyPlugin` ends the
session and hands the browser back to CHS, so a trial after it may never be shown — with the debrief
there, caregivers sometimes saw no debrief at all, and the Google Sheet upload, which fires from the
debrief's `on_load`, was skipped with it. One consequence to keep in mind: the sheet row is now
written before the caregiver reaches the exit survey, so a family who withdraws there will already
have a row in the sheet. CHS remains the source of truth; delete the row by its `session_id` if that
happens.

Story pages play their narration and advance on their own (~0.9 s after the audio ends); a "hear again"
button replays, and a Next button appears only if audio fails. Choice pages make the two characters
clickable when the narration ends; the chosen one is highlighted; on Why? pages a text box appears for the parent to type the child's
answer (saved as `why_text`; the webcam recording is the backup) before clicking Next. The ball item gives corrective feedback up to 3 attempts.

**Leaving early.** Every task page carries a small, muted "Leave study" button (top-right), with a
confirm step behind it so a child cannot trigger it with one tap — "Keep going" is the prominent
button and resumes the narration where it paused. Choosing to leave flags that row `exited_early: 1`,
ends the nested task timeline and carries straight on to stop-recording, the debrief and the exit
survey, so the family is never stranded mid-story and the partial data still reaches both CHS and the
sheet. Verified: leaving on the first page lands on the trial that follows the task, with the
remaining stories skipped. `allow_exit: false` on a trial removes the button from that page.

Progress: a shelf of five stars (top-left) fills as the child goes — one after practice and one after each
story, each with a short reward page (big star flies to the shelf; confetti and "You did it!" on the fifth).

A narrator character (bottom-right) lip-flaps with the audio level (Web Audio analyser; falls back to
random flapping if the browser blocks analysis) and blinks; it grins briefly after each choice.
**It is off (`narrator: false` in the protocol), because the lip sync glitched.** The fallback is the likely
cause: when the browser refuses the analyser (CORS on the audio, or autoplay policy) the mouth flaps at
random instead of with the speech. `narrator: true` brings it back; it also controls the dance break below,
and `assetLists({ narrator: false })` keeps its 14 frames out of the preload.

After the four comprehension checks, and before the DVs, each trial shows a **recap page**: one row per
classmate — the protagonist, the classmate, then what they were told (green tick) and what they were not
told (red cross) — while the narration says "So, to remind you. P did tell C1 X, but P didn't tell C1 Y.
And P did tell C2 Y, but P didn't tell C2 X." It auto-advances when the line ends (14–25 s depending on
the trial; roughly 75 s added per child across the four trials). Emotion icons are whole figures that
shrink to an illegible speck at card size — the tear disappears — so those are framed on the head via
`.o3-face`; animal icons fit whole. Turn it off with `remind: false` in `buildTimeline` (or `?remind=0`
on the test page). The lines live in `design.py` as `<trial>_recap_<hi content>_<A|B>`.

Each DV page (better friends / ice cream / candy) carries, above the question, a **still of each
encounter** — the moment the protagonist told that classmate the thing — side by side with a black
line between, in classmate 1 / classmate 2 order. The stills are the encounter scene itself, cropped
to `G.dvp.crop` and drawn inside a box of the same shape, so they are the page zoomed rather than
redrawn; two things are changed for legibility at that size: the houses are dropped (they crop to
fragments of wall and window) and an emotion is shown as a close-up of the face, since the
whole-figure icon loses its tear when small. The two characters below stay the only clickable
things, in the same left/right roles as in practice, so what the child does is unchanged. The
geometry is identical on all three DV pages, so the stills do not move or re-animate between them.
Turn them off with `shots: false` in `buildTimeline` (or `?shots=0` on the test page), which restores
the plain two-character page; left unset, they follow `remind`.

Why? prompts are controlled by `why` in `buildTimeline` (`'friend'` = after the better-friends question only, the
default; `'all'` = after every DV and the two practice sharing items; `'none'`).

## Dance break / cartoon break

After the second story's star the narrator dances centre-stage for ~12 s (8 GPT-made frames in `assets/narrator/dance_*.png`,
`dance: true` in the protocol). **Both are off now** — the dance is the narrator, so it needs `narrator: true` as well; with
both off there is no mid-way break at all and story 3 follows the third star. A cartoon can be added as well: pass `video: { mid: BASE_URL + 'video/mid.mp4' }` (plays after the dance)
or `video: { end: ... }` (after the fifth star). A video page plays `video/mid.mp4` (with `video/mid.webm` as a codec fallback) full-stage,
then advances on its own; a Skip button appears after 5 s. **`video/mid.mp4` is currently an 8-second placeholder.** Put the real
clip there (suggested: a Caminandes short from the Blender Foundation, CC-BY — https://studio.blender.org/films/ or
https://www.caminandes.com; 30–60 s, 720p H.264, under ~20 MB) and make the webm twin with
`ffmpeg -i video/mid.mp4 -c:v libvpx-vp9 -b:v 800k -c:a libopus video/mid.webm`. Credit the film in the debrief.
To also play one at the very end, pass `video: { mid: ..., end: ... }` in `chs_protocol_template.js`; to drop the break, pass `video: {}`.

## Versions

One of V1–V8 is drawn at random per session (`version` is stamped on every row). Per version, from the CSV:
trial order (Williams square), which classmate gets the higher-rung content per trial (pattern P/Q →
`recording` A/B), SH emotion order and scene (sad at lunch vs recess), PF animal roles (owl vs rabbit as the
favourite; the other is the fact — note the owl fact "owls can turn their heads almost all the way around"
is new and needs sign-off), practice best-friend side and ball holder.

Recorded per choice row: `block, position, trial, item, protagonist, left, right, hi_content, lo_content,
hi_told_to, hi_classmate, recording, choice (left/right), choice_name, chose_hi (1 = picked the classmate told the
higher-rung content), correct (memory checks and ball), rt (ms from when clicking was enabled), attempts,
audio_ok, why_text`, plus practice fields `best_side, chose_best`. Story rows carry the same context with `choice = null`.

## Audio to record

`audio/narration_script.csv` lists every file and its text (91 lines; the encounter lines come in A and B
variants because the classmate named changes). Record each as its own file, save as mp3 with the listed name,
and drop them over the placeholders — nothing else changes. Keep ~0.3 s of silence at the end of each clip.

## Recording with ElevenLabs

`build/make_audio_elevenlabs.py` records every line in `audio/narration_script.csv` with a given voice (see the
comment at the top for the three commands). It writes the same file names, so nothing else changes; commit and push `audio/`.

## Rebuilding

```
python3 build/build.py            # design.json, dist/, index.html   (edit src/ and build/design.py, not dist/)
python3 build/make_audio.py       # placeholder TTS for any missing audio key (needs ../tts/*.onnx + piper)
node test/run_test.js V3 shots    # headless run (needs test/node_modules; see test/package.json)
```

Narration wording lives in `build/design.py` only. After changing a line there, rebuild, regenerate the
script, and re-record just that clip with the voice already in `audio/.voice` — naming the key keeps it
to one line and leaves the other recordings untouched:

```
python3 build/build.py
ELEVEN_API_KEY=sk_... ELEVEN_VOICE_ID=$(cat audio/.voice) python3 build/make_audio_elevenlabs.py <key>
```

## Known gaps / decisions still open

- Consent, purpose, payment and debrief texts are adapted from the Relationship Detective protocol and need to match the IRB amendment.
- **`chs_response_uuid` fills on a CHS preview session.** It was empty in early testing, because CHS
  does not put the response id in the page URL, which is where the protocol first looked. A preview
  session on 20 Nov 2026 came through with a real uuid, so one of the fallbacks in `chsResponseId()`
  reaches it. Still unconfirmed on a live session. Every sheet row also carries `session_id`,
  generated by the protocol and stamped on every jsPsych row, so a sheet row can be matched to its
  CHS response record either way.
- `assets/bg/juicebox.png` and `cookies.png` are unused since the practice items became the test
  items; they are kept in `assets/` but are no longer preloaded.
- Adult version (Qualtrics/Prolific) not built; the same `assets/` and `design.json` can drive it.
- No server-side balancing of versions (random draw); check the version counts as data come in and, if needed, restrict `Object.keys(D.versions)` in `buildTimeline` to the under-sampled ones.
