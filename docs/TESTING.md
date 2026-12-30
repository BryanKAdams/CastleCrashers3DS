# Verification and limitations

## Development evidence — December 29, 2026

The following diagnostic results are not from the final player build and do not establish a playable beta.

### Real game files in Azahar

- The current Steam data layout has 233 asset packages, verified during local unpacking for the owner's copy.
- Actual game scripts reached title scenes, character selection, the opening cutscene and the barracks. Scripted movement and attacks were demonstrated. Level 1 was loaded by a direct diagnostic jump, not a completed ordinary level transition.
- Bottom-screen inventory tabs have been exercised. A later controller-mapping test completed 960 emulator frames.
- All 124 image comparisons from three pre-cook test runs matched the uncooked result; emulator loading times fell substantially. Neither this test nor the timings below validate long-session memory stability.

| Scene | Uncooked load (Azahar) | Prepared load (Azahar) |
| --- | ---: | ---: |
| Title | 30.3 s | 5.3 s |
| Character select | 30.0 s | 4.3 s |
| Barracks | 22.8 s | 3.7 s |
| Level 1 (diagnostic jump) | 6.9 s | 0.9 s |

### Local setup validation (not a public release)

- The development wrapper staged all 233 local packages, 4 font files, and 466 owner-provided audio files (46 music, 420 effects) without errors. It used the runtime's expected 32 kHz stereo PCM16 format, preserved filename case, and checked nonempty frame-aligned outputs.
- Complete private staging measured 694,721,141 bytes; neither firmware nor saves were copied. Four synthetic setup tests passed, exercising staging, refusal to overwrite saves, bad archive/manifest rejection, and missing package rejection.
- This validates the owner's local staging, not compatibility with other installs, complete gameplay, or a distributable installer. No actual game data was included in this repository.

### Synthetic scenes on physical New 3DS XL

These are **synthetic engine renderer tests**, not real levels or player FPS measurements.

| Scene | CPU average | CPU max | GPU average |
| --- | ---: | ---: | ---: |
| Light | 4.5 ms | 35.0 ms | 3.4 ms |
| Median | 13.2 ms | 42.6 ms | 7.4 ms |
| Heavy | 18.4 ms | 47.8 ms | 12.5 ms |
| Heavy, smoothed edges | 18.4 ms | 48.9 ms | 15.3 ms |

The 30 FPS frame budget is 33.3 ms; GC spikes can exceed it. Physical real-game performance, controls, audio, long-term saves and full progression are unverified.

## Release gates

- Validate normal interactive player CIA, installation, controls, title → first level → combat, level transitions, saves and cold reload.
- Exercise sound and local-only asset setup; fix or document menu/text and rendering gaps.
- Test actual player on supported New 3DS hardware. Test sustained play and memory pressure, not just synthetic scenes.
- Audit package and dependencies: no game files, music, converted game data, save files, signing keys or debug controls in distributed package.
- Document any remaining defects and exact supported versions.
