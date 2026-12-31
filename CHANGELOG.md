# Changelog

## v0.1.6 crowded encounter performance

- Cache frequently repeated small sound effects in a bounded 3 MiB PCM cache. Large effects and music still stream from local data.
- Reduce repeated ActionScript property/child and SWF symbol lookups without changing game behavior.
- Matched Azahar stress fixtures: slime encounter mean guest script/update time 18.41 to 7.44 ms (59.6% lower); troll encounter 16.31 to 14.78 ms (9.4% lower). Worst troll spike did not improve.
- All 108 matched top/bottom images were byte-identical; sampled actor state matched, with no skipped draws or audio underruns. This is targeted emulator evidence, not physical hardware FPS. Experimental VRAM staging is not included in the shipping player.
- No new data or audio conversion is required when upgrading from 0.1.5; existing prepared data and saves remain compatible.


## v0.1.5 - equipped weapon and pause save/exit
- Correct actual equipped-weapon map icons.
- Pause: Y opens Save and Exit; Y confirms save and returns to the world map, B cancels. Failed writes preserve the previous save and cancel exit without extra retries.
- Controller-only 4,100-tick Azahar route retained XP 33, gold 4, weapon 3 and unlock flags, restored after cold process restart. Separate blocked-write fixture verified failure handling.
- No game data or text changes; 0.1.4 players need only the CIA. All 17 setup tests passed. No complete campaign or 0.1.5 physical console validation. One confirmed Swamp Village merchant line remains unresolved.

## v0.1.4 - dialogue, map and freeze fixes
- Recover 467 verified English rows (361 literal IDs and 106 dynamically selected rows) from the matching current Steam 3.3 executable. Restore original map labels, final magic trainer page and additional merchant bubbles.
- Fix false GPU timeout on backwards emulator-clock samples using an independent bounded wait budget, and clamp negative profiling deltas; genuine stalls still stop safely. Retain the collision/combat-loop and looping PCM guards.
- Setup and text-only repair: 17 tests passed. Existing players update the CIA and strings_en.txt only, no complete recook.
- A confirmed Swamp Village merchant line and optional/overflow IDs remain unresolved; exact natural freeze awaits reporter retest. No complete campaign or physical hardware validation.

## v0.1.3 - early-room freeze and dialogue fixes
- Bound and validate both native wall-group collision loops, preventing a reproducible hang on invalid numeric bounds.
- Exact old/new Azahar callback regression: old tick 900 stall; new 1,100 ticks and ten handled cases.
- Ordinary 3,400-tick input route reached Royal Hall combat, three kills, save/map and re-entry; zero skipped draws or audio underruns.
- Recover 42 additional Barracks tutorial text fields from the matching owner-local Steam executable, for 44 entries total. An optional text-only repair preserves other valid local rows. Item and combat trainer first-page bubbles verified visually.
- Existing installs: update CIA plus strings_en.txt via the text-only repair; no recook. Other dialogue and the reporter's natural freeze trigger remain unverified.

## v0.1.2 - magic trail fix
- Correct character-specific magic charge aura; particles expire instead of repeating after R release.
- Green Knight, Pink Knight and Hatty verified with real controller sequences in Azahar; no skipped draws or audio underruns.
- Same title ID and data format; existing users can update only the CIA. Audio-only repair from 0.1.1 remains available.

## v0.1.1 - audio setup update
- Added audio-only repair for existing installations; no CIA reinstall or game extraction needed.
- Validates all 46 music and 420 SFX entries, including darkjet and cling1/2. Rejects incomplete, duplicate or malformed outputs.
- The exact 0.1.0 player CIA is unchanged. Setup and regression tests use complete locally converted audio.
- Windows owner-local audio-only conversion verified; still experimental, physical gameplay unverified.

## v0.1.0 - experimental public beta
- First asset-free public CIA and local setup ZIP.
- Native PICA200 rendering, early gameplay, control hints, map navigation and checkpoint saving/cold reload.
- Port-authored pause/resume, sound toggle and clean exit.
- Local optional text extraction, including verified partial lobby fallback for the matching executable.
- Exact dependency notices and release checksums.
- Emulator-tested only; original title/options, dialogue, full campaign and physical hardware gameplay validation remain incomplete.
