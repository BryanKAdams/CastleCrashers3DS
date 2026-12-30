# v0.1.2 testing and limitations

## Emulator evidence
- Normal boot enters character selection at about 30 guest ticks/s, not a complete original title flow.
- Controller-only Barracks to Royal Hall progression; combat, gold and XP, actual save followed by cold reload.
- Final navigation candidate: 3,400 control-only QA frames, XP 48 to 72 after two kills, save/map, map re-entry, 19.1 MiB linear free at map, no reported skipped draws or PCM underruns.
- Frozen CIA revision has pause/resume, sound toggle and clean exit: 79 paused loop ticks without VM advancement; normal movement after resume; zero audio underruns in that run.
- Matching owner-local text fallback restores two lobby labels on one verified executable revision. A 1,150-frame control run progresses from lobby to Barracks and pause/resume without skipped draws or PCM underruns.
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

## Hardware
No physical console gameplay run of the frozen player. Earlier synthetic GPU benchmarks are not gameplay FPS evidence. No end-to-end campaign, multiplayer, all characters/levels, or older console compatibility claim.

## Remaining limitations
Missing original title/options and much menu/tutorial/dialogue text, some imperfect visuals, potential long first loads and later-game memory issues. Full story progression, broad storefront/revision compatibility, and physical hardware performance unverified. Requires New 3DS extended application memory; homebrew launcher 3DSX is not supported. Checkpoint save behavior only, not arbitrary mid-level saving. Keep backups.

## Release identity
The standalone CIA and included CIA are byte-identical. SHA-256 A090BB6BE77C3541C3CE1AA66D50AB7332206E09CBB17B9E639C402580B82EAB. Code-only ExeFS, generic Homebrew icon, no RomFS or commercial assets. Exact matching CXI tested in Azahar.