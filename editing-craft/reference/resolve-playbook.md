# Resolve playbook: the toolbox (Resolve 21.0.4.5 Free) and how to combine it

Three layers: **Resolve API tools** (act inside Resolve) | **local ffmpeg tools** (render new files, never touch sources) | **manual** (what no API reaches).

## Resolve API tools (through the bridge)
Inspect: `bridge_status`, `project_info`, `list_media`, `list_timelines`, `timeline_overview`, `edit_list_get`
Build: `import_media`, `create_bin`, `create_timeline`, `duplicate_timeline`, `edit_list_build` (NEW timeline from ranges = cut/trim/reorder), `append_clips` (auto-creates tracks, read-back verified), `cut_between_cameras`
Adjust: `set_clip_transform` (zoom/pan/rotate/crop/opacity), `set_retime_quality`, `add_marker`
Grade: `set_cdl`, `set_lut`, `copy_grade`  | Look: `export_frame` (PNG of any timeline frame)
Titles: `insert_title` (best effort) | Output: `render` (needs confirm=true), `render_status` | Safety: `backup_project`

## Local ffmpeg tools (new files in %LOCALAPPDATA%\ResolveClaude\media; sources untouched; then import_media + edit_list_build)
`analyze_clips` (best clips/segments + contact sheets) | `make_slow_motion`, `make_speed_ramp` | `make_transition_clip` | `process_audio` (normalize / dialogue / music_duck), `measure_loudness` | `make_lut`, `preview_look`

## Still manual (no API in 21.0)
Native transitions and keyframes, Resolve's own speed %/Retime Controls, Fairlight mixer/clip gain/automation, qualifiers/Power Windows/tracking/curves, razor/trim of existing timelines (we rebuild instead), Studio-only AI (Magic Mask, transcription, Speed Warp, Voice Isolation).

## Recipes
| Want | Do |
|---|---|
| Cut / trim / remove a section | `edit_list_get` -> adjust ranges -> `edit_list_build` (NEW timeline; end exclusive) |
| Best clips/parts from uploads | `analyze_clips` -> LOOK at the sheets -> shortlist table -> approval -> `edit_list_build` |
| Slow motion at an exact speed | `make_slow_motion` (60 fps source = true) -> `import_media` -> place with `edit_list_build` |
| Speed ramp | `make_speed_ramp` -> import -> place |
| Transition between two shots | `make_transition_clip` -> import -> `A[..place_A_until] + clip + B[place_B_from..]` |
| Jump-cut punch-in | `edit_list_build` segments, then `set_clip_transform` ZoomX/ZoomY 1.10-1.15 on alternate items |
| J/L cut | audio range offset from video range (`media=2` vs `media=1`, own `record` frames) |
| Cinematic look | `make_lut` -> `preview_look` on a frame -> `set_lut` (strength 40-80%) -> `export_frame` -> LOOK, check skin |
| Fix exposure/colour balance | `set_cdl` (slope = brightness of highlights, offset = shadows, power = mids), verify with `export_frame` |
| One look across clips | grade one, `copy_grade` to the rest |
| Clean/level dialogue, duck music | `process_audio` dialogue / music_duck -> import -> replace the clip audio (`media=2`) |
| Title/caption | `insert_title` -> `export_frame` to check; otherwise manual |
| Review points | `add_marker` colours: Red = problem, Green = keep, Blue = info, Yellow = check |
| Final export | ask the user, then `render(confirm=true)` and poll `render_status` (or manual Deliver page) |

## Frame math
frame = seconds x fps. Source frames use the **clip's** fps; record frames use the **timeline** fps (read both: `list_media`, `timeline_overview`). Pre-rendered files (slow-mo, transitions, audio) are written at the timeline fps, so seconds x timeline fps. Marker/record frames are relative to timeline start. `append_clips` end is exclusive. After every write read back with `timeline_overview` and compare requested vs actual. Mixed-fps sources on one timeline are conformed by Resolve; prefer matching the timeline fps.

## Workflow template: short-form montage (vertical)
1. `bridge_status`, `project_info`, `list_media`; `backup_project`.
2. `analyze_clips` on the uploads; view sheets; propose shortlist + order (hook first); get approval.
3. Pre-render extras: `make_slow_motion` / `make_speed_ramp` on the hook peak, `make_transition_clip` between key shots, `process_audio` for any speech or the music track.
4. `import_media` each result; `edit_list_build` the sequence; `timeline_overview` to verify.
5. Grade: `make_lut` + `preview_look`, `set_lut`, `copy_grade`, `export_frame` and look at 2-3 frames.
6. `insert_title`/markers; `export_frame` check; ask before `render`.
