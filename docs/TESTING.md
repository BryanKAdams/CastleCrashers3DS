# v0.1.0 testing and limitations

## Emulator evidence
- Normal boot enters character selection at about 30 guest ticks/s, not a complete original title flow.
- Controller-only Barracks to Royal Hall progression; combat, gold and XP, actual save followed by cold reload.
- Final navigation candidate: 3,400 control-only QA frames, XP 48 to 72 after two kills, save/map, map re-entry, 19.1 MiB linear free at map, no reported skipped draws or PCM underruns.
- Frozen CIA revision has pause/resume, sound toggle and clean exit: 79 paused loop ticks without VM advancement; normal movement after resume; zero audio underruns in that run.
- Matching owner-local text fallback restores two lobby labels on one verified executable revision. A 1,150-frame control run progresses from lobby to Barracks and pause/resume without skipped draws or PCM underruns.
- Setup: Windows owner-local staging validated 233 game packages, 4 fonts, 466 audio files. 10 synthetic installer/text tests passed with the current release layout. Unsupported/malformed data and existing output paths are rejected.

## Hardware
No physical console gameplay run of the frozen player. Earlier synthetic GPU benchmarks are not gameplay FPS evidence. No end-to-end campaign, multiplayer, all characters/levels, or older console compatibility claim.

## Remaining limitations
Missing original title/options and much menu/tutorial/dialogue text, some imperfect visuals, potential long first loads and later-game memory issues. Full story progression, broad storefront/revision compatibility, and physical hardware performance unverified. Requires New 3DS extended application memory; homebrew launcher 3DSX is not supported. Checkpoint save behavior only, not arbitrary mid-level saving. Keep backups.

## Release identity
The standalone CIA and included CIA are byte-identical. SHA-256 E98B128046425C763E72AAE768550BD9AD19AF667140DF4EFF336D854E658B95. Code-only ExeFS, generic Homebrew icon, no RomFS or commercial assets. Exact matching CXI tested in Azahar.