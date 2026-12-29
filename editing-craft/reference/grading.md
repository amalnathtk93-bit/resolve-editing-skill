# Color grading (Resolve Color page logic)

## Order of operations: correct, then grade
1. **Input / colour management**: convert log/HDR to the working space first (CST or project colour management). Rec.709 footage can skip.
2. **Exposure**: set black and white points on the waveform (shadows not piled on the floor, no flat line at the top).
3. **Balance**: neutralise casts. RGB parade levels on something white/gray; Temp/Tint or Lift/Gain hue.
4. **Contrast** (use Pivot), then **saturation** (contrast shifts perceived saturation, so saturation second).
5. **Shot match**: compare neighbouring clips on scopes and with a reference still / split screen. Match before any look.
6. **Secondaries**: qualifier (hue/sat/lum) and/or Power Windows (+ tracking). Magic Mask is Studio only. Keep selections tight; if a key needs to be monstrous, redo the primary.
7. **Look**: creative colour, LUT (reduce strength via Key output gain), split tone.
8. **Texture last**: grain, halation, bloom, vignette; judge at delivery size.

A typical clip needs 4-7 serial nodes. Use parallel/layer only when you have that exact problem. Name nodes. Toggle a node off (Ctrl+D) to see what it does; Shift+D for before/after.

## Scopes
- **Waveform**: luminance across the frame. 0 = black, 1023 = white (10-bit). Crushed = piled at the bottom; clipped = flat at the top.
- **RGB parade**: channels level on neutrals; blue high = cool shot.
- **Vectorscope**: hue = angle, saturation = distance. Skin should sit on/near the skin-tone line (red-yellow) for all complexions.
- Scopes for correction; eyes plus a reference still for the look. Laptop screens lie, and your eye adapts to casts within minutes.

## Look building blocks
tonal curve | black/white colour | palette (which hues are emphasised) | saturation | split tone | texture | vignette.
- **Film-like is mostly tonal**: gentle S-curve, lifted toe (blacks a few units above 0), soft highlight shoulder, restrained saturation (rolled off at extremes), 2-3 hue families, protected skin, then grain/halation.
- **Teal and orange**: Lift toward teal (~190-200 deg on the wheel), Gain slightly toward orange (~30-40 deg), orange push smaller than teal; protect skin; if foliage turns turquoise, pull Green hue back toward yellow. Do not turn every background teal.
- **Warm highlights / cool shadows** (sun vs sky) is a safe split tone; the reverse feels vintage or unsettling.
- **Bleach bypass**: saturation down ~35-45, contrast up ~25-35, firm S-curve, a little grain. Pale, hard skin by design; suits war/crime/industrial.
- **Faded/matte**: lifted blacks; careful, it washes out on bright displays and shows noise.
- **Golden hour**: warm highlight push, cool-held shadows, soft rolloff so warmth does not go orange.
- Mood: warm = positive/intimate, cool = distant/negative; the grade can signal time or location changes.

## Mistakes
Grading before correcting; oversaturation; crushed blacks; clipped highlights; orange/plastic skin; one look slammed on unmatched shots; effects that are seen rather than felt; grain/halation too strong; skipping the skin check; trusting an uncalibrated display.

## Bridge reality (what we can do now)
- **Looks as LUTs**: `make_lut(look, strength)` writes our own .cube (teal_orange, warm_golden, bleach_bypass, film_fade, cool_clean, bw_contrast). `preview_look(frame_or_clip, lut)` shows the result on a frame BEFORE touching the timeline. `set_lut(track, item_id, lut_path, node_index)` applies it to a node (read back).
- **Primary tweaks as CDL**: `set_cdl(track, item_id, node_index, slope, offset, power, saturation)`. Slope ~ gain (highlights), offset ~ lift (shadows, small values ~0.02), power ~ gamma (mids), saturation. Resolve has no CDL getter: check with `export_frame` and LOOK at the PNG.
- **Match shots**: grade one clip, then `copy_grade(src, dst[])`.
- **Verify**: `export_frame(frame, name)` -> PNG of the timeline at that frame (shows grade, titles, transitions).
- Order of work still applies: correction node first (CDL), look node second (LUT at reduced strength 40-80%), judge on scopes + eyes.
- Still manual: scopes-driven correction, qualifiers/Power Windows/tracking, curves, node-tree surgery, Color Warper.
- Never trust a LUT blindly: check skin on the exported frame; lower the strength if skin goes orange/green.
