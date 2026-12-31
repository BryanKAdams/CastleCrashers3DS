# v0.1.6 testing and limitations

## Emulator evidence
- Normal boot enters character selection at about 30 guest ticks/s, not a complete original title flow.
- Controller-only Barracks to Royal Hall progression; combat, gold and XP, actual save followed by cold reload.
- Final navigation candidate: 3,400 control-only QA frames, XP 48 to 72 after two kills, save/map, map re-entry, 19.1 MiB linear free at map, no reported skipped draws or PCM underruns.
- Frozen CIA revision has pause/resume, sound toggle and clean exit: 79 paused loop ticks without VM advancement; normal movement after resume; zero audio underruns in that run.
- Earlier matching owner-local text fallback restored two lobby labels on one verified executable revision. A 1,150-frame control run progresses from lobby to Barracks and pause/resume without skipped draws or PCM underruns.
- Setup: Windows owner-local staging validated 233 game packages, 4 fonts, 466 audio files. 10 synthetic installer/text tests passed with the current release layout. Unsupported/malformed data and existing output paths are rejected.

## 0.1.1 audio setup verification
- The earlier missing-effect warnings came from a partial emulator audio pack; all three named SFX already existed in the supported local Steam assets.
- New repair-only staging generated exactly 46 tracks and 420 effects from owner-local files. All 466 PCM outputs matched the prior full setup byte for byte. The staging tree contained only audio, no CIA or save data.
- 13 synthetic setup and text tests passed with the distributed package, including missing-required-effect rejection despite a correct count, invalid PCM rejection and existing-folder preservation.
- Two 3,400-frame emulator replays using the complete audio pack completed with 79 SFX callbacks per run and zero underruns or logged unavailable audio. They did not independently reproduce the three specific combat callbacks. No new player build was required.

## 0.1.2 magic charge regression
- Matched 1,300-frame old/new Green Knight runs reproduced the wrong looping particles and verified the correction. Pink Knight and Hatty each passed 1,250-frame controller-only runs.
- All corrected runs emitted the selected effect while holding R; the original particle art faded after release. No skipped draws or audio underruns.
- No data conversion or audio changes; exact released CXI contents match the tested player.

## 0.1.3 early-room regression
- Targeted v0.1.2 playback stalled at tick 900 on an invalid wall-group collision argument. The 0.1.3 build handled ten malformed/valid-range calls in both axes, advanced to 1,100 ticks, and had zero skipped draws and zero logged audio underruns. This reproduces a specific hang, not necessarily every natural trigger.
- Raw owner-local data plus regular controller input completed 3,400 ticks, entered Royal Hall at tick 1,205, defeated three enemies (34 XP), returned to map, saved and re-entered combat. 168 sound callbacks, 3,577,600 retired DMA frames, zero underruns/skipped draws. No spontaneous invalid-bound warning.
- Exact owner-local English extraction expanded from 2 to 44 rows, retaining other valid rows on optional merge. The item and combat trainers' first pages display text in the original bubbles in the ordinary input captures. Three later magic tutorial rows and subsequent dialogue are not confidently mapped.
- All 17 synthetic setup and text tests passed, including unsupported revision rejection and preservation of existing local rows. Text-only repair writes a new directory, never edits the SD or saves.

## 0.1.4 dialogue, map and GPU-clock regression
- The current supported Steam 3.3 executable yields 467 verified English rows (361 literal and 106 dynamically chosen). Exact fingerprint and per-row hashes are checked; no older executable is required. A confirmed Swamp Village merchant line (ID78) and optional/overflow IDs are unresolved. Source/record verification is not the same as an individual runtime check.
- Matched Azahar fixtures verified the map footer/location labels, the final magic trainer page and selected merchant bubbles. These fixtures do not establish natural campaign progression.
- A negative emulator clock delta previously underflowed the GPU wait timer. Targeted regression exercised the independent bounded wait budget and profiling clamp. Genuine GPU stalls still stop safely; the reporter needs to retest the precise natural freeze.
- All 17 packaged tests passed after the final documentation-only repack. Installer and text extractor code are identical to the tested candidate.

## 0.1.5 equipped weapon and pause save/exit
- 4,100 ticks of ordinary controller-only Azahar gameplay verified the equipped-weapon display and pause Save and Exit route. XP 33, gold 4, weapon 3 and unlock flags survived the save and cold process reload.
- Separate blocked-write fixture left the prior save intact and canceled the map exit without additional retries. This is targeted failure evidence, not exhaustive filesystem fault testing.
- All 17 packaged installer tests passed. The 467-row extractor is identical to the v0.1.4 release, no recook needed.

## 0.1.6 crowded encounter performance

- Cache frequently repeated small sound effects in a bounded 3 MiB PCM cache. Large effects and music still stream from local data.
- Reduce repeated ActionScript property/child and SWF symbol lookups without changing game behavior.
- Matched Azahar stress fixtures: slime encounter mean guest script/update time 18.41 to 7.44 ms (59.6% lower); troll encounter 16.31 to 14.78 ms (9.4% lower). Worst troll spike did not improve.
- All 108 matched top/bottom images were byte-identical; sampled actor state matched, with no skipped draws or audio underruns. This is targeted emulator evidence, not physical hardware FPS. Experimental VRAM staging is not included in the shipping player.
- No new data or audio conversion is required when upgrading from 0.1.5; existing prepared data and saves remain compatible.

All 17 synthetic installer and text-extractor tests passed with the packaged 0.1.6 setup. The standalone and packaged CIA match byte for byte.

## Hardware
No completed physical console gameplay run of the v0.1.6 frozen player. A separate VRAM diagnostic stalled on the first GPU frame; the diagnostic is not the released player. A prior v0.1.4 first-boss hardware report does not validate this release. Earlier synthetic GPU benchmarks are not gameplay FPS evidence. No end-to-end campaign, multiplayer, all characters/levels, or older console compatibility claim.

## Remaining limitations
Missing original title/options and remaining menu/tutorial/dialogue text, some imperfect visuals, potential long first loads and later-game memory issues. Full story progression, broad storefront/revision compatibility, and physical hardware performance unverified. Requires New 3DS extended application memory; homebrew launcher 3DSX is not supported. Checkpoint save behavior only, not arbitrary mid-level saving. Keep backups.

## Release identity
The standalone CIA and included CIA are byte-identical. SHA-256 02CF164D24CAE2A3FE1A81BF23F64DC364DDC74832C49F81685766AF4B06A00B. Code-only ExeFS, generic Homebrew icon, no RomFS or commercial assets. Exact matching CXI tested in Azahar.
