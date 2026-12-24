# mawq3ak — the «موقعك» channel video pipeline

Code-driven Arabic vertical videos for a Cairo clinic/shop owner audience. No stock footage, no after-effects project: every frame is React, every sound is synthesised with ffmpeg, and the voice is the only recorded input.

This repo holds the locked template. A new episode is a new `content.ts`, a new set of voice wavs and two build scripts, with no redesign.

Built and shipped with this pipeline:
- intro clip, 5s, 1080x1920 (the brand sting)
- episode 1, 36.0s, five principles, live on TikTok
- episode 2, 56.9s, booking, five principles, cover still for the profile grid

---

## Versions

| thing | version |
| --- | --- |
| Node | 22.24.0 |
| Remotion (`remotion`, `@remotion/cli`) | 4.0.551 |
| React | 19 |
| TypeScript | 7.1.2 |
| ffmpeg | any recent build with `loudnorm`, `alimiter`, `silencedetect` |

The renders were produced on a single-core box, which is why the commands below render in chunks. On a normal machine you can drop the chunking and render the whole composition in one go.

## Install

```bash
npm install
```

`node_modules` and `out/` are not in this repo.

## What is where

```
src/
  Root.tsx              composition registry: Intro, Avatar, Video, Cover, FontTest
  index.ts              registerRoot
  fonts.ts              @font-face registration + ensureFonts() (see the font gate)
  Intro.tsx             the 5s intro sting
  Avatar.tsx            1080x1080 profile avatars
  channel/
    content.ts          THE SCRIPT. All on-screen Arabic lives here.
    timeline.ts         GENERATED. Frame timings for every scene. Do not edit by hand.
    Video.tsx           the channel composition, switches theme
    ChannelLight.tsx    scene switchboard + burned-in word-timed captions
    light.tsx           every scene component: hook, five points, close, CTA, end card, teaser, cover
    kit.tsx, scenes.tsx legacy dark-theme scenes used by episode 1
public/
  fonts/                woff2 files, Noto Kufi Arabic 700 is the locked face
  audio/vo/final/       the voice lines that actually get placed (s1..s8, teaser)
  audio/vo/s/           the untouched originals of the same lines
  audio/sfx/            synthesised effects, rebuilt by scripts/build-audio.py
scripts/
  measure-speech.py     writes speech-ends.json (where each line's speech stops)
  build-timeline.mjs    writes src/channel/timeline.ts + mix-plan.json + sfx-cues.json
  build-audio.py        synthesises the effects and the final mix -> out/mix.wav
  speech-ends.json      GENERATED
  mix-plan.json         GENERATED
  sfx-cues.json         GENERATED
```

## Making a new episode

1. **Write the script into `src/channel/content.ts`.** `HOOK_HEADLINE`, `HOOK_LINES`, `HOOK_SUB_A/B`, `POINTS[0..4]` (`title`, `short`, `caption`), `CLOSE_TITLE`, `CLOSE_SUB`, `NEXT_VIDEO_TOPIC`, `CTA_LINE`. Use the client's own wording; do not improve it.
2. **Drop the voice lines in** as `public/audio/vo/final/s1.wav` to `s8.wav` plus `teaser.wav` (48kHz mono is fine). Keep the untouched copies in `public/audio/vo/s/`. Never trim them.
3. **Measure the speech:**
   ```bash
   python3 scripts/measure-speech.py
   ```
   Prints `duration / speechEnd / tail` per line and writes `scripts/speech-ends.json`.
4. **Build the timeline:**
   ```bash
   node scripts/build-timeline.mjs
   ```
   Writes `src/channel/timeline.ts`, `scripts/mix-plan.json`, `scripts/sfx-cues.json`. Prints the scene table. Sanity-check the printed `totalSeconds` before rendering anything.
5. **Build the audio:**
   ```bash
   python3 scripts/build-audio.py
   ```
   Synthesises every effect and writes `out/mix.wav` (voice + effects, sidechain-ducked, limited).
6. **Render the video** (see below), then mux with `out/mix.wav`.
7. **Look at real frames** before you call it done. Extract stills at the hook, each card, the close, the end card and the teaser, and read them at full size. Not a contact sheet, not the DOM.

## Render

Composition `Video` is the channel template. `Cover` is the profile-grid still.

Chunked render (what was actually used, 1 CPU core, roughly 45-70s per 400 frames):

```bash
rm -rf node_modules/.cache
npx remotion render Video out/chunks/a000-426.mp4   --frames=0-426   --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/b427-853.mp4   --frames=427-853  --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/c854-1280.mp4  --frames=854-1280 --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/d1281-1707.mp4 --frames=1281-1707 --props='{"theme":"dark"}' --log=error
```

Split the frame range on `TOTAL_FRAMES` from `src/channel/timeline.ts`, four roughly equal chunks.

Concat and mux:

```bash
cd out/chunks
printf "file '%s'\n" a000-426.mp4 b427-853.mp4 c854-1280.mp4 d1281-1707.mp4 > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy ../silent.mp4

cd ..
ffmpeg -y -i silent.mp4 -i mix.wav \
  -map 0:v:0 -map 1:a:0 -c:v copy \
  -af "alimiter=limit=0.85:level=false" \
  -c:a aac -b:a 192k -ar 48000 \
  -t 56.933 -movflags +faststart final.mp4
```

`-t` must equal `TOTAL_SECONDS` from the timeline, otherwise the last frame is held or cut.

Cover still (a separate file, never a frame pulled from the video):

```bash
npx remotion still Cover out/cover.png --props='{"theme":"dark"}' --log=error
```

## Verify

```bash
ffprobe -v error -show_entries format=duration,size,bit_rate \
  -show_entries stream=codec_name,width,height,r_frame_rate,nb_frames,sample_rate,channels \
  -of default=noprint_wrappers=1 final.mp4

ffmpeg -hide_banner -i final.mp4 -af loudnorm=print_format=summary -f null -
ffmpeg -hide_banner -ss <teaser_start> -i final.mp4 -af volumedetect -f null -
```

Code-driven Arabic vertical videos for a Cairo clinic/shop owner audience. No stock footage, no after-effects project: every frame is React, every sound is synthesised with ffmpeg, and the voice is the only recorded input.

This repo holds the locked template. A new episode is a new `content.ts`, a new set of voice wavs and two build scripts, with no redesign.

Built and shipped with this pipeline:
- intro clip, 5s, 1080x1920 (the brand sting)
- episode 1, 36.0s, five principles, live on TikTok
- episode 2, 56.9s, booking, five principles, cover still for the profile grid

---

## Versions

| thing | version |
| --- | --- |
| Node | 22.24.0 |
| Remotion (`remotion`, `@remotion/cli`) | 4.0.551 |
| React | 19 |
| TypeScript | 7.1.2 |
| ffmpeg | any recent build with `loudnorm`, `alimiter`, `silencedetect` |

The renders were produced on a single-core box, which is why the commands below render in chunks. On a normal machine you can drop the chunking and render the whole composition in one go.

## Install

```bash
npm install
```

`node_modules` and `out/` are not in this repo.

## What is where

```
src/
  Root.tsx              composition registry: Intro, Avatar, Video, Cover, FontTest
  index.ts              registerRoot
  fonts.ts              @font-face registration + ensureFonts() (see the font gate)
  Intro.tsx             the 5s intro sting
  Avatar.tsx            1080x1080 profile avatars
  channel/
    content.ts          THE SCRIPT. All on-screen Arabic lives here.
    timeline.ts         GENERATED. Frame timings for every scene. Do not edit by hand.
    Video.tsx           the channel composition, switches theme
    ChannelLight.tsx    scene switchboard + burned-in word-timed captions
    light.tsx           every scene component: hook, five points, close, CTA, end card, teaser, cover
    kit.tsx, scenes.tsx legacy dark-theme scenes used by episode 1
public/
  fonts/                woff2 files, Noto Kufi Arabic 700 is the locked face
  audio/vo/final/       the voice lines that actually get placed (s1..s8, teaser)
  audio/vo/s/           the untouched originals of the same lines
  audio/sfx/            synthesised effects, rebuilt by scripts/build-audio.py
scripts/
  measure-speech.py     writes speech-ends.json (where each line's speech stops)
  build-timeline.mjs    writes src/channel/timeline.ts + mix-plan.json + sfx-cues.json
  build-audio.py        synthesises the effects and the final mix -> out/mix.wav
  speech-ends.json      GENERATED
  mix-plan.json         GENERATED
  sfx-cues.json         GENERATED
```

## Making a new episode

1. **Write the script into `src/channel/content.ts`.** `HOOK_HEADLINE`, `HOOK_LINES`, `HOOK_SUB_A/B`, `POINTS[0..4]` (`title`, `short`, `caption`), `CLOSE_TITLE`, `CLOSE_SUB`, `NEXT_VIDEO_TOPIC`, `CTA_LINE`. Use the client's own wording; do not improve it.
2. **Drop the voice lines in** as `public/audio/vo/final/s1.wav` to `s8.wav` plus `teaser.wav` (48kHz mono is fine). Keep the untouched copies in `public/audio/vo/s/`. Never trim them.
3. **Measure the speech:** `python3 scripts/measure-speech.py` prints duration / speechEnd / tail per line and writes `scripts/speech-ends.json`.
4. **Build the timeline:** `node scripts/build-timeline.mjs` writes `src/channel/timeline.ts`, `scripts/mix-plan.json`, `scripts/sfx-cues.json` and prints the scene table. Sanity-check `totalSeconds` before rendering anything.
5. **Build the audio:** `python3 scripts/build-audio.py` synthesises every effect and writes `out/mix.wav` (voice + effects, sidechain-ducked, limited).
6. **Render the video** (see below), then mux with `out/mix.wav`.
7. **Look at real frames** before you call it done. Extract stills at the hook, each card, the close, the end card and the teaser, and read them at full size. Not a contact sheet, not the DOM.

## Render

Composition `Video` is the channel template. `Cover` is the profile-grid still.

Chunked render (what was actually used, 1 CPU core, roughly 45-70s per 400 frames):

```bash
rm -rf node_modules/.cache
npx remotion render Video out/chunks/a000-426.mp4   --frames=0-426   --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/b427-853.mp4   --frames=427-853  --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/c854-1280.mp4  --frames=854-1280 --props='{"theme":"dark"}' --log=error
npx remotion render Video out/chunks/d1281-1707.mp4 --frames=1281-1707 --props='{"theme":"dark"}' --log=error
```

Split the frame range on `TOTAL_FRAMES` from `src/channel/timeline.ts`, four roughly equal chunks.

Concat and mux:

```bash
cd out/chunks
printf "file '%s'\n" a000-426.mp4 b427-853.mp4 c854-1280.mp4 d1281-1707.mp4 > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy ../silent.mp4

cd ..
ffmpeg -y -i silent.mp4 -i mix.wav \
  -map 0:v:0 -map 1:a:0 -c:v copy \
  -af "alimiter=limit=0.85:level=false" \
  -c:a aac -b:a 192k -ar 48000 \
  -t 56.933 -movflags +faststart final.mp4
```

`-t` must equal `TOTAL_SECONDS` from the timeline, otherwise the last frame is held or cut.

Cover still (a separate file, never a frame pulled from the video):

```bash
npx remotion still Cover out/cover.png --props='{"theme":"dark"}' --log=error
```

## Verify

```bash
ffprobe -v error -show_entries format=duration,size,bit_rate \
  -show_entries stream=codec_name,width,height,r_frame_rate,nb_frames,sample_rate,channels \
  -of default=noprint_wrappers=1 final.mp4

ffmpeg -hide_banner -i final.mp4 -af loudnorm=print_format=summary -f null -
ffmpeg -hide_banner -ss <teaser_start> -i final.mp4 -af volumedetect -f null -
```

Targets that shipped: -14.3 LUFS integrated, -1.2 dBTP true peak, LRA under 4.

---

## Gotchas, in the order they cost time

**1. The font gate. Every frame renders in the wrong Arabic face without it.**
`Channel` and `ChannelLight` must call `ensureFonts()` inside a `delayRender()` before drawing, and only release the handle when it resolves. Without that gate the headless browser paints its fallback Arabic font and every frame looks subtly wrong; it looks like a CSS problem, it is not. `src/fonts.ts` registers the faces, `src/channel/Video.tsx` exports the gate.

**2. `rm -rf node_modules/.cache` before every render you intend to ship, video and still.**
Remotion happily reuses a stale webpack bundle after a `src` edit. The symptoms are frames from a previous version of the code, or a still that ignores the change you just made. The still renderer shares the same cache.

**3. Never trim the voice wavs. Not even "trailing silence".**
The last phoneme of an Arabic word decays over more than 50ms. Every trim shortens the line past the end of the speech and the client hears each sentence chopped. This shipped twice before it was caught. The card length comes from where the speech ends (`scripts/speech-ends.json`), the audio is placed byte for byte, and the file's own trailing silence is absorbed by the gap that follows. Check a line's tail with the last 60ms RMS: it must be below -45 dBFS, both in the original wav and in the placed mix.

**4. The sidechain duck silently kills every effect after the last voice line.**
The effects bus is ducked by the voice bus. If the voice bus ends before the programme does, the duck stays closed and everything after it is dropped: the ring, the whoosh, the teaser sting. `build-audio.py` pads the voice bus with `apad=whole_dur=<total>` before splitting. If a sound is missing at the end of the video, this is why.

**5. Measure with `-hide_banner`, not `-v error`.**
`loudnorm` and `volumedetect` print at info level. Under `-v error` they print nothing, the grep returns empty, and it reads exactly like "no data" instead of "measurement suppressed". This nearly shipped an unmeasured audio claim.

**6. Arabic headline sizing is a measurement, not a taste.**
Usable measure is `1080 - 2*60 = 960px`. At Noto Kufi Arabic 700 with `wordSpacing: -5`, budget about **0.54em per character including spaces**. A `nowrap` headline must be measured against that before you pick a size; the same template needed 130px for a short hook and 102px for a longer one. `letter-spacing` must stay `0`: any letter-spacing breaks Arabic joining. What actually fixes Arabic display type is line-height (Noto Kufi needs about 1.44-1.5, never 1.06), `wordSpacing: -5px`, and hand-splitting the lines so no line ends on lone punctuation.

**7. The 1:1 profile-grid safe band.**
A 1080x1920 asset cropped to a 1:1 grid cell keeps `y 420..1500`. Cover text belongs inside that band with margin: the shipped cover sits at `y 699..940`. Covers must be a still from the `Cover` composition, never a frame pulled from the video, or the rise animation catches the headline mid-fade.

**8. Cairo and Tajawal break Arabic letter joining in this headless Chrome.**
They render disconnected letters. IBM Plex Sans Arabic shapes correctly. Noto Kufi Arabic 700 is the locked face for the channel template; do not swap it without rendering a frame and looking at it.

**9. The AAC encoder overshoots a -1.0 dBTP WAV master.**
A master limited to -1.0 dBTP measured about -0.2 dBTP after encoding. Limit at `0.85` (-1.4 dBFS) before the encode and the delivered file lands at about -1.2 dBTP.

**10. ffmpeg's default mono to stereo upmix drops 3 dB per channel.**
Use `pan=stereo|c0=c0|c1=c0` when building the mix buses.

**11. One CPU core means chunked renders.**
A 56s 1080x1920 render is roughly 45-70s per 400 frames. A shell call capped at two minutes can take two chunks; plan the loop around that or the render gets killed mid-chunk.

**12. Re-render after a timing change, not just a visual one.**
Visual-only edits can reuse `out/mix.wav`. Any change to a line duration, a gap or the number of lines moves the scene boundaries and the effect cues, so the timeline, the audio and the video all have to be rebuilt and the `-t` in the mux updated.

## Design rules for this channel

- Dark theme, near-black ground, one warm accent for the thing the viewer should do.
- Noto Kufi Arabic 700 for display, 400 for body. No other Arabic face.
- Numbered cards 1-5, a before/after mockup pair on each, a one-line caption under it.
- Brand mark only on the end card. Never a personal name in a channel video.
- Close on a question plus one ask. The teaser names the next topic and the video ends on its last word.
- Every effect synthesised in `build-audio.py`. No third-party audio.
