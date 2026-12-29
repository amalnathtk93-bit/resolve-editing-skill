# DJ mixing: what makes a mix sound good (our own synthesis, 2026-12-07)

Sources: public guides (see sources.md, section "DJ mixing"). Nothing downloaded. Numbers are starting points; judge by ear.

## The core ideas
1. **Mix phrases, not beats.** Dance tracks run in 4-beat bars grouped into phrases of 8 (sometimes 4 or 16) bars. Something changes at each
   phrase end (riff, bass, breakdown, drop). Start the incoming track on a phrase start so changes land together. Matching BPM alone ("sync")
   is not mixing.
2. **Know the downbeat.** A beat grid is not enough; bar 1 of a phrase must be found. Cut in and out on phrase boundaries only.
3. **One track dominates at a time.** Two full tracks at once clash. Cut the incoming bass first (match gain *before* cutting), blend highs/mids,
   then **swap the bass on a phrase boundary** (down on one, up on the other). Never run two kicks/basslines at full level.
4. **Mix where it is safe.** Outro/intro over drums-only parts cannot clash (no key, no vocal, no bassline). Do NOT overlap two vocals or two
   melodies unless the keys are compatible. Safest spots: intro of B over outro of A; or at a drop after the crowd has heard the track.
5. **Key:** Camelot wheel: same number, +-1 number, or same number other letter (A minor 8A -> 7A, 9A, 8B). Software key detection is wrong
   often (reports of 14-59% error), so trust ears. A key clash in a *long* blend sounds amateur; a short cut/echo-out hides it.
6. **Cut, don't boost.** Make space by cutting EQ; avoid boosting past about +3 dB. Keep headroom.
7. **Energy arc, not a flat line.** Warm-up (low/medium) -> build -> peak -> release (breather) -> finale. Do not sit at peak for 8 minutes;
   after a big moment give a lower-energy section; end on a rise or a memorable closer.
8. **Tension and release:** before a drop take things out for 1-2 beats; the return on the phrase is the payoff.
9. **Choose the right next song first, mix second.** Song fit beats technical perfection. Genres/moods that differ a lot want a hard cut, echo-out,
   breakdown/no-drums bridge or a tempo-bridge, not a 16-beat layered blend.
10. **Transition length by phase:** warm-up long blends (16-32 bars); peak short and punchy (2-8 bars or a hard cut on the downbeat).

## Transition recipes (what to do instead of one generic crossfade)
- **Phrase-aligned bass-swap blend (8-16 bars):** B in with low cut, highs fade in, swap bass at the phrase line, A out. For similar-key, similar-feel tracks.
- **Drum-only blend:** overlap A's drum-only outro with B's drum-only intro. Safe for any key.
- **Hard cut on the downbeat:** A ends at a phrase end (even with an echo/reverb tail), B starts at bar 1. Best for contrasting songs and peak energy.
- **Echo-out / reverb throw:** feed A's last word/hit into delay, cut dry A at the phrase end, B drops in. Hides key/tempo gaps.
- **Filter sweep (high-pass A up while B in) / riser:** builds tension before a drop.
- **Breakdown swap:** let A go to its breakdown, bring B's drop in when A's build ends.
- **Tempo bridge:** if BPM differs more than about 8%, change tempo gradually inside the blend, or cut instead.

## Mix-down and mastering (a DJ mix is already mastered tracks, but the sum needs care)
- Level-match every track *segment* before mixing (by LUFS of the segment you use, not the whole file).
- Leave headroom while mixing (peaks about -3 dBFS before mastering); fix any quiet/loud tracks so volume is even through the mix.
- Final: limiter on the master catches mid-transition overloads; loudness normalise for the destination (about -14 LUFS web; true peak <= -1.5 dBTP;
  lossy export needs margin). Compare to a reference track.
- Check the mix at the transition points on the waveform and by listening; fix what clashes.

## Do next time (checklist)
1. Detect key (chroma) and bar/phrase structure per track; get section map (intro/verse/chorus/breakdown/drop/outro) from energy + spectral change.
2. Pick order by song fit + key (Camelot) + energy arc; propose to user with reasons before building.
3. For each pair choose a recipe from above based on key match, vocals present, and energy change. Prefer phrase-aligned cuts and drum-only/instrumental overlaps.
4. Keep overlaps short (4-8 bars) unless it is a drums-only or same-key blend. Keep one bass at a time.
5. Verify by listening to every join (user) and by measuring; ask the user what exactly sounded wrong before iterating.
