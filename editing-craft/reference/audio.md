# Audio and sound design

Viewers forgive rough visuals before bad sound. Hierarchy: **speech > meaningful sounds > music bed > ambience.**

## Voice chain (typical order)
light noise reduction -> DeHum 50/60 Hz if needed -> high-pass ~80 Hz -> gentle EQ -> de-ess -> compression ~3:1 (a few dB of reduction) -> level.
Keep an unprocessed copy for A/B. Do not over-denoise (watery artefacts).

## Levels (starting points)
| Element | Target |
|---|---|
| Dialogue peaks | -6 to -12 dBFS (web ~ -6) |
| Music under voice | 15-25 dB below the voice (bed ~ -18 to -24 dBFS); at least ~10 LU separation |
| Music solo (no voice) | up toward voice level |
| SFX | ~ -12 to -18; transients (whooshes/hits) may peak ~ -8 briefly; or 4-10 dB under voice |
| Ambience / room tone | -30 to -24 dBFS |
| Never | 0 dBFS (clipping) |

## Loudness delivery
| Destination | Integrated | True peak |
|---|---|---|
| YouTube / web / most social | -14 LUFS | <= -1 dBTP (-2 if louder) |
| Podcast | -16 LUFS | <= -1 dBTP |
| EBU R128 broadcast | -23 LUFS | -1 dBTP |
| US ATSC A/85 | -24 LKFS | -2 dBTP |

Louder than target just gets turned down. Measure integrated loudness over a full play (Fairlight loudness meter).

## Ducking
Four keyframes per line: bed level, duck just before the first word, hold to the last word, return a little later (up slower than down). If two lines are less than ~1 s apart, stay ducked. Sometimes remove music entirely under the key moment. Lock the voice edit before ducking.

## Music editing
Cut on bar downbeats; hide with a short crossfade (constant power behaves like a dissolve); keep the real ending; let the music breathe at full level before the first line and after the last. At 120 BPM one bar = 2 s.

## SFX and sound design
- Ask: is it on screen, or does it mark a change? If neither, leave it out. One whoosh on the cut that matters beats nine whooshes.
- Sync: transient on the contact frame; if it feels soft, **one frame early**, never two (early sound is far more noticeable than late). Whoosh peak on the cut, tail gone before the next word. Riser ends on the cut/impact.
- Layer a hit: transient (when) + body (what) + tail (how big/where).
- Voice centre; effect panned gently toward its on-screen source; no hard pans.
- Ambience: start before the shot and overlap across cuts. **Room tone** under every cut and in gaps (never dead silence). Build in layers on separate tracks. No intelligible speech in ambience.
- 2-4 frame fades at cut points to remove clicks.

## Bridge reality (what we can do now)
- `measure_loudness(path)`: integrated LUFS, true peak, LRA (read-only).
- `process_audio(src, preset, target_lufs)`: renders a NEW file (video stream copied untouched): `normalize` (two-pass loudness to -14 LUFS web, true peak <= -1.5 dBTP), `dialogue` (high-pass 100 Hz, light denoise, 3:1 compression, de-ess, loudness), `music_duck` (src = voice, `music` = bed at music_db, sidechain-ducked under the voice, then loudness). It reports before/after LUFS.
- Workflow: `process_audio` -> `import_media` the result -> `edit_list_build` / `append_clips` it in place of the original (media=2 for audio only).
- Not scriptable in Resolve 21.0: Fairlight mixer/clip-gain/keyframes, so per-clip riding and fades on the timeline are manual (or baked in by the pre-render above). Voice Isolation exists in the API but is Studio-only.
