---
name: editing-craft
description: Editing, pacing, transitions, color grading, audio mixing and short-form/YouTube conventions, mapped to what the resolve-claude bridge can actually do. Use when planning or performing any video edit in DaVinci Resolve.
---
# Editing craft (our own synthesis)

Written from reading public guides (list in reference/sources.md). Nothing downloaded, no code copied. Numbers are
**starting points to judge by eye/ear, not laws**.

## The decision loop (use every time)
1. **Goal**: platform, length, audience, emotion. (Ask if unknown.) Long-form YouTube / short-form vertical / film-style differ a lot.
2. **Inspect**: `bridge_status` -> `list_media` -> `timeline_overview`. Never guess ids or frames. With many uploaded clips, **select the best clips/parts first** (clip-selection.md).
3. **Plan out loud** as an edit list (clip, in, out, why). Get approval for anything large.
4. **Backup**: `backup_project` (+ `duplicate_timeline`). Build on a NEW timeline.
5. **Rough cut -> structure -> pace -> cover (b-roll/text) -> audio -> grade -> deliver.** Do not polish early.
6. **Verify**: re-read `timeline_overview`; report requested vs actual; tell the user what to eyeball.

## Core principles
- **Cut is the default transition.** Anything else must answer "what changed?" (time, place, topic, beat). -> reference/transitions.md
- **Why cut here?** Priority when rules conflict: emotion > story > rhythm > eye-trace/continuity (Murch's ordering). -> reference/cutting.md
- **Pace has shape**: vary shot length; contrast makes fast feel fast; leave "breaths". -> reference/cutting.md
- **Correct first, then grade.** Exposure -> balance -> contrast -> match -> secondaries -> look -> texture. -> reference/grading.md
- **Audio is more than half of perceived quality.** Voice first, music 15-25 dB under voice, loudness -14 LUFS web. -> reference/audio.md
- **Hook + retention** rules for YouTube / Shorts / Reels / TikTok. -> reference/platforms.md
- **The toolbox (32 tools) and recipes**: what each tool does, what is still manual. -> reference/resolve-playbook.md
- **Choosing the best clips and best parts** (measure with the analyzer, then look at frame sheets). -> reference/clip-selection.md
- **Slow motion**: fps table, Resolve methods, speed ramps, what the API can/can't set. -> reference/slow-motion.md
- **Exact Resolve UI steps** (trim modes, shortcuts, color nodes, Fairlight chain, deliver), learned from tutorial transcripts. -> reference/resolve-ui.md
- **DJ mixing** (phrases, bass swap, key, energy arc, transition recipes). -> reference/dj-mixing.md

## Honesty rules
- Say plainly when a task needs something no tool reaches (native transitions/keyframes, Resolve's own speed %, Fairlight automation, qualifiers/tracking). Use the pre-render or manual route and say which.
- Look at your output: `export_frame` after any grade/title/transition and view the PNG; do not claim a look works from numbers alone.
- Never `render` without the user's explicit OK.
- Taste is the user's. Offer 2 options with a recommendation; don't over-ask.
