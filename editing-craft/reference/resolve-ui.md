# DaVinci Resolve how-to (learned from tutorial transcripts, in our own words)

Use this to give the user exact manual steps for things the bridge cannot do. Resolve 20/21 UI; Free unless marked **(Studio)**. Shortcuts are defaults and can be remapped (DaVinci Resolve menu > Keyboard Customization).

## Pages (bottom bar)
Media (import/organise/sync) | Cut (fast two-timeline editing) | Edit (main hub, most work happens here) | Fusion (VFX/motion graphics) | Color | Fairlight (audio) | Deliver (export). Each page is a different "mode" sharing the same project.

## Media page
- Media storage panel only browses disk (hover-scrub previews). A clip is in the project only once it is in the **media pool** (drag in, or right-click > Import Media / File > Import).
- Drag a whole folder onto the **bin list** to keep its folder structure as bins; drop on the pool itself to flatten.
- Organise: bins, **metadata** (scene/take/angle/description in list view; add or remove columns by right-clicking the header), **keywords** (auto-make smart bins per keyword), **smart bins** (live filters, e.g. Scene contains 4). Audio classification tagging is **(Studio)**.
- **Auto-sync audio** (Free): select camera clip + separate-recorder clip(s) > right-click > Audio Sync > Autosync Audio > "Synchronize using waveform". It swaps in the good audio; check the "Synced Audio" column. Some clips legitimately fail (no usable audio).
- Project backup: right-click project > Export Project (.drp). (Bridge `backup_project` does the same.)

## Edit page mechanics
- Source viewer (left) previews a clip; timeline viewer (right) is the real movie. Double-click a clip to load the source viewer; Source Tape mode scrubs all clips of a bin as one strip.
- Media pool = ingredients, source viewer = looking at one, timeline = the plate.
- Start the first clip at the very start of the timeline (no dead black).
- **Trim** by dragging a clip edge (selection mode). Mark **I / O** in the source viewer before dropping a clip so only the wanted part goes in.
- Modes: Selection (A) | **Trim edit mode (T)**: hover on a cut: both brackets = **roll** (move the cut, total length unchanged); one bracket = **ripple** (changes length, shoves the rest); drag in the clip's middle = **slip** (change which source part shows) | **Blade (B)** | **Dynamic trim (W)**: J/K/L to trim by keyboard; U toggles left/centre/right side; Alt+U toggles video/audio; hold K + J/L = frame by frame.
- **Linked selection** on for dialogue so blade/delete hit audio+video together; off when you need to cut one track only. Do not leave the blade selected while navigating; press A to return.
- A dashed cut line = footage is continuous through the cut ("through edit"); right-click > Delete Through Edit to heal it.
- **Snapping** (magnet) helps hit exact frames/playhead; toggle off for free movement.
- **Insert vs Overwrite**: insert pushes later clips right; overwrite replaces what is under the playhead.
- Fast cutting: remap keys: Razor -> S; Trim > Ripple > "Start to Playhead" -> Q, "End to Playhead" -> W. Then S = cut, Q = cut + ripple-delete everything left, W = cut + ripple-delete everything right. One hand, no gaps.
- Ctrl/Cmd+F = full-screen preview. Ctrl/Cmd+Z undo.
- Timeline height: drag the track edge taller to see waveforms; spikes show where slates/claps are.

## Cut page
Same media pool/viewer/inspector idea built for speed: **two timelines of the same edit** (top = whole movie zoomed out, bottom = zoomed in detail). Good for quick assemblies; Edit page does the rest.

## Color page (workflow as taught)
- Layout: viewer centre, gallery left, node editor right, palettes below (Primaries wheels, Curves, Qualifier, Windows, Tracker, Scopes).
- **Wheels**: Offset (whole image), Lift (shadows), Gamma (mids), Gain (highlights); the slider under each wheel = brightness of that range; double-click the dot to reset; each wheel and each palette has a reset arrow. Also Temp, Tint, Contrast + **Pivot**, Saturation, Color Boost. Quick beginner pass: Gain/brightness -> Temp -> Tint -> Contrast -> Saturation.
- **Scopes**: waveform (set to Y/luma with colorize off for tone work; bottom = black point, top = white). Keep shadows off the black line while balancing. Parade for matching/cast; vectorscope + skin-tone line for faces.
- **Curves**: bottom-left point = black, top-right point = white; add points by clicking; use for targeted tonal ranges that wheels cannot reach.
- **Nodes**: one node per job, labelled (right-click > Node Label). Add serial node: Alt+S. Keep secondaries *after* the balance node so they work on the cleanest signal. Skin masks key best after a good white balance (true skin tone first).
- **Secondary**: Power Window (circle/linear/polygon/curve/gradient; pin tool for curve points) = geometric select; **Qualifier** = hue/sat/luma select (click to sample; click-and-drag samples a wider range; highlight/wand mode shows the matte). Windows can be **tracked** in the Tracker palette (needs a window; Analyze Forward; scrub to check); check the track afterwards.
- **Stills**: right-click viewer > Grab Still; select other clips (Ctrl/Cmd-click) > right-click still > Apply Grade. Match same-shot clips together; different shots need individual tweaks.
- **Auto-balance (Studio)** exists; manual wheels preferred for control.
- Colour management/CST first for log or HDR footage.

## Fairlight / audio workflow (dialogue)
1. Set level: select clip > right-click > **Normalize Audio Levels** > "Sample Peak Program", target about -9/-10 dBFS for dialogue (watch the meter).
2. Split dialogue onto separate tracks per speaker/mic/location so each gets its own processing.
3. Loop a short range (Range tool, loop on) while tuning.
4. Mixer order that works: **EQ -> Dynamics -> Effects**.
5. **EQ**: band 1 high-pass ~100-120 Hz for dialogue; cut muddiness (~200-400 Hz, by ear); gentle boost ~4-8 kHz for clarity. Re-check peaks (~-1 dB after gain) on the meter.
6. **Dynamics**: compressor ratio ~2-3:1 for dialogue, threshold around -24 (adjust), gain reduction not beyond ~-6 dB; makeup gain back up to ~-10 dB. **Expander** (not hard gate) at about -30 dB to lower noise between words; raise ratio to drop it faster.
7. **Effects**: multiband compressor (preset like "Impact and Balance") restores body after cleanup; De-esser for harsh S.
8. **Voice Isolation (Studio)**: Inspector > track > Voice Isolation; use small amounts (~10-15%) for echo/noise; 100% sounds artificial.
9. Dialogue Leveler (Studio) balances loud/soft; final limiter on the master; normalise the mix for web (-14 LUFS, see audio.md).
Free-version path: normalise + EQ + compressor + expander + multiband + de-esser all exist; only voice isolation/leveler/some AI need Studio.

## Deliver
Set In (I) and Out (O) on the timeline first. Presets (YouTube 4K, Vimeo, TikTok...) or "H.264/H.265 Master", MP4 container if you do not want MOV. Check resolution and frame rate (timeline defaults match project). Name + location > **Add to Render Queue** > **Render All**. Then watch the result. (Bridge does **not** render; user clicks.)
