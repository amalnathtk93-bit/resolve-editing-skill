# Slow motion

Researched from public tutorials/articles (see sources.md). The rule that matters most: **real slow motion needs more frames than the timeline plays. Made-up frames (optical flow) are a fallback.**

## When to use it
Peaks of action: hair flip, turn, wave break, jump, a reveal, an emotional beat. Not on talking (lip-sync/pitch), not across a whole clip (loses energy), and it fits music: slow on the beat/drop or the lyric, then return to speed. Audio: mute or replace under slow-mo (pitch drops, voice sounds wrong).

## Footage frame rate -> speed (table)
Speed % = timeline fps / source fps.
| Source fps | on 24 timeline | on 30 timeline |
|---|---|---|
| 30 | 80% | 100% (no slow-mo) |
| 50 | 48% | 60% |
| 60 | 40% | **50%** |
| 120 | 20% | 25% |
| 240 | 10% | 12.5% |
Source at/below the timeline rate cannot slow down cleanly (24 or 20 fps clips on a 30 fps timeline are already frame-repeated). Shoot slow-mo at >= 2x timeline fps (60 or 120).

## Resolve methods
1. **Conform (cleanest for high-fps clips)**: Media Pool > right-click clip > Clip Attributes > Video Frame Rate = timeline rate. The whole clip then plays as slow-mo with no invented frames (60 -> 30 = 50%). Affects that clip everywhere it is used.
2. **Change Clip Speed**: select the timeline clip, **R** (or right-click > Change Clip Speed), enter % (50 = half), tick **Ripple Sequence** so later clips move, Change. Good for B-roll.
3. **Retime Controls**: **Ctrl+R** (Cmd+R Mac) shows the speed bar; add a speed point where the slow part begins/ends and set the segment's speed. This is how you do a **speed ramp**: ease into and out of the slow segment (abrupt speed jumps feel jarring).
4. **Retime Process** (Inspector > Video > Retime and Scaling): *Project*, *Nearest* (repeats frames, choppy), *Frame Blend* (smoother, ghosting; fallback when optical flow warps), *Optical Flow* (synthesises frames; best for non-high-fps; can warp hands/hair edges, fast crossing motion, motion blur). **Motion Estimation** presets: Standard Faster/Better, Enhanced Faster/Better (best quality, heavy), **Speed Warp** is Studio only. Project default lives in Project Settings > Master Settings > Frame Interpolation; the clip setting overrides it.
5. Heavy retime: turn on render cache (or render the segment), then check playback; look for warping on edges, hair, hands.

## Making it look good
- Slow only the peak (0.5-1.5 s of source) and return to normal speed; long slow-mo drags.
- For made-up frames keep the slowdown modest (>= 50%); extreme slowdowns of 24/30 fps footage look smeared.
- Shutter: footage shot with a 180-degree shutter has natural blur; very fast shutters look strobey when slowed.
- Reduce visible artefacts: try Enhanced Better, or Frame Blend, or shorten the slowed range; avoid frames with crossing foreground objects.
- Match the cut: start the slow-down on a movement already in progress (cut on action); put a whoosh/impact sound or music hit at the speed change; ramp length ~6-15 frames at 30 fps.
- Grade and stabilise after retime decisions are made (retime changes what each frame holds).

## Common mistakes
Slowing 24/30 fps footage a lot with Nearest; slowing a talking clip; forgetting Ripple Sequence (overlaps next clip); slow-mo on a clip with camera shake; abrupt speed jump; leaving original audio on; slow-mo on every shot (kills the effect).

## What the bridge can do now
- **Exact speed and ramps are rendered locally** (new file, source untouched, muted):
  - `make_slow_motion(src, start_seconds, end_seconds, speed_percent, timeline_fps, interpolate)`: 60 fps source at 50% on a 30 fps timeline = true slow motion (no invented frames); lower-fps sources use optical-flow (`auto`) or `blend`. Range 5-400 %.
  - `make_speed_ramp(src, start, end, slow_start, slow_end, speed_percent, ease_seconds)`: normal -> eased slow -> eased normal, built from short steps of intermediate speeds.
  - Then `import_media` the returned path and place it with `edit_list_build` / `append_clips` (the clip's fps equals the timeline fps, so frames = seconds x timeline fps).
- `set_retime_quality` still exists for live Resolve retimes (RetimeProcess / MotionEstimation presets).
- Pick moments with `analyze_clips` (flags high-fps sources) and LOOK at the sheets; slow only the 1-2 s peak.
- Remaining manual: Resolve's own speed % / Retime Controls (the API cannot set them), and audio for slow-mo clips (we render them muted: add a sound hit or music).
