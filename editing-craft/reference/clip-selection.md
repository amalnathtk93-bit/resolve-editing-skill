# Choosing the best clips and the best parts

Goal: from a pile of uploaded footage, shortlist the strongest clips and the strongest *moments* in them, then cut only those. Two stages: **measure** (tool) then **look** (assistant/human). Measuring alone is not enough.

## Stage 1: measure (`tools/analyze_clips.py`, local ffmpeg only, read-only)
`python tools/analyze_clips.py OUTDIR clip1 clip2 ... [--seg 3] [--top 2]`
It reports per clip: duration, fps, resolution, audio yes/no, scene cuts, a per-second score, the top non-overlapping segments (never straddling a scene cut), notes (high-fps = slow-motion candidate, low resolution, very short, no audio), plus a 12-frame contact sheet PNG.
Score = sharpness (blur detect) + exposure (not too dark/blown) + motion (some is good, very high = shake) + audio level. Weights: 0.35/0.25/0.25/0.15 (no audio: 0.40/0.30/0.30).
**What it cannot judge:** faces, eyes closed, expressions, framing, story, content relevance, a flattering vs unflattering moment. It once ranked a dark hair-only close-up highly. Never skip Stage 2.

## Stage 2: look (view the contact sheets)
Open the sheets of the shortlisted clips (sheet frame i is at i x sheet_interval_s seconds, left-to-right, top-to-bottom). For each candidate window check:
- Subject visible, in focus, well framed (not cropped by accident, not back of head unless intended).
- Faces: eyes open, natural expression, no mid-blink/mid-word frame as the first or last frame.
- No camera bump, whip, flash, overexposed/pink/glitch frames, lens covered, accidental floor shots.
- Something *happens* (a gesture, turn, smile, wave break, look to camera) rather than idle time.
- Light/colour is usable (grading can fix mild casts, not blown highlights).
- Resolution/fps compatible with the timeline (see below).
If a sheet is ambiguous, extract a few full-size frames at the candidate in/out points and look.

## Ranking rules (what "best" means)
1. **Hook candidates**: the single most striking, clear, moving moment goes first (short-form: open on it).
2. **Variety**: mix shot sizes (wide / medium / close) and angles; avoid three near-duplicate takes; pick the best take of each beat.
3. **Technical gate**: prefer higher resolution/sharper; downrank very low res (<480p short side) unless it is the only coverage; note mixed fps (20/24/30/60) on one timeline.
4. **Audio**: if the clip has speech, keep complete phrases; do not cut mid-word; prefer clean takes.
5. **Motion**: keep the peak of the action; cut out lead-in dead time and tail.
6. **Length**: pick 1.5-4 s windows for short-form, 3-6 s for calmer long-form; shorter if the moment is brief.
7. **Orientation**: vertical vs horizontal source vs the delivery format; plan crop/zoom or a blurred-background fill rather than silently stretching.

## In/out points
- In: a few frames *before* the action begins (anticipation), on a stable frame, not mid-blink.
- Out: just after the action lands; cut on action where possible (see cutting.md).
- Leave 2-4 frames of handle beyond the in/out for J/L cuts and transitions (check source length).
- Frames = seconds x clip fps (use the clip's own fps for source frames; timeline fps for record frames). `append_clips` end is exclusive.

## Output format (what to hand the user)
A shortlist table: clip, window (s), why it was picked, fps/resolution, flags (slow-mo candidate, low res, needs crop), plus a proposed order. Mark anything judged only by metrics as "unverified by eye". Then ask for approval before building the timeline.

## Bridge hand-off
Convert each chosen window to `append_clips` entries: start = round(t_in x clip_fps), end = round(t_out x clip_fps), record frames laid back-to-back at timeline fps. Build on a NEW timeline, verify with `timeline_overview`.

## Privacy
Footage is analysed locally (ffmpeg on this machine). Do not upload clips or frames anywhere. Footage of people: describe neutrally, do not guess identities.
