# Transitions

**Default = straight cut.** A transition draws attention to the join, so it must say something. Pick 1-3 styles per video and repeat them (feels designed, not decorated). Six 0.3 s transitions in a 30 s video is about 2 s of effect.

| Transition | Means | Use | Typical length | Avoid |
|---|---|---|---|---|
| Cross dissolve | time passes / two ideas linked | montage, place/time jump, calm music | 0.5-1 s (0.3-1.5); 2-4 s reads as longing/sad | between busy frames (muddy midpoint); hiding a bad cut |
| Dip/fade to black | ending / chapter break | start, end, major section | 1-2 s at the end; dips 6 frames-2 s | mid-thought |
| Dip to white | memory, dream, impact | flashback, flash moment | ~0.5-1 s | overuse |
| Whip pan / motion blur | speed, "meanwhile", energy | vlogs, action, reveals | a few frames; cut on the blurriest frame | no blur (looks like a stutter); changing direction each time |
| Wipe | stylised jump | retro/playful/graphic, chapters | 0.4-0.8 s | slow soft wipes (slideshow look) |
| Push/slide/zoom | hand-over | lists, product, short-form | 0.2-0.5 s | long talking sections |
| Match cut | idea link | see cutting.md | 0 (it is a cut) | near-miss |

Rules:
- Fade **audio with the picture** on fades; add 2-4 frame audio fades at cuts to avoid clicks.
- Whip pans: same direction and speed out of A and into B; shutter ~1/50-1/60 or add directional blur.
- Wipe/slide direction should follow motion in the shots.
- Dissolve length should follow the music tempo.
- In-camera transitions (whip, lens block, matched framing) often beat plugin effects; suggest them for the next shoot.
- Fix "choppy" with J/L cuts, room tone and cutaways before any effect.

Resolve bridge: **Resolve 21.0 has no transition API**, so we render the transition ourselves:
`make_transition_clip(clip_a, a_out_seconds, clip_b, b_in_seconds, kind, duration)` writes a NEW clip that blends the last `duration` s before A's out point into the first `duration` s of B (kinds: dissolve, fadeblack, fadewhite, wipeleft/right, slideleft/right/up, circleopen/close, pixelize, zoomin, radial, smoothleft, horzopen, distance; audio cross-faded when both have audio).
Edit list: `A[start .. place_A_until]` + the transition clip + `B[place_B_from .. end]` (the tool returns both trim points), then `import_media` the clip and `edit_list_build`.
Constraints: 0.1-3 s; A needs `duration` seconds of footage before its out point, B after its in point; sizes/fps are normalised to A's size and the given fps. Native Resolve transitions remain a manual option (Effects > Video Transitions).
