# Castle Crashers 3DS

**Unofficial native New Nintendo 3DS port by BryanKAdamsTV.**

[Download experimental beta v0.1.6](https://github.com/BryanKAdams/CastleCrashers3DS/releases/tag/v0.1.6) | [Setup guide](docs/GUIDE.md) | [Testing](docs/TESTING.md) | [Discord](https://discord.gg/WD84X5wzyX)

> Early public test: v0.1.6 gameplay tested in Azahar, not yet verified on a physical console. Expect missing original dialogue, incomplete menus, slow loads and other bugs. A complete campaign is not validated.

## What you need
- Homebrewed **New** Nintendo 3DS, New 3DS XL or New 2DS XL with FBI. Original 3DS models are not supported.
- Your own matching current Steam 3.3 copy of Castle Crashers; other executable fingerprints are rejected by the text extractor.
- Python 3.11+, NumPy and FFmpeg, installed separately. Windows setup tested; macOS/Linux CLI intended but unverified.
- FAT32 SD card, at least 1 GB free, and backups of existing saves.

Download the Setup ZIP (recommended). Its asset-free CIA comes with local data conversion scripts. The separate CIA is only for users who already have matching prepared data. Follow the guide to convert your own installation; no game files are included.

**0.1.6 update:** faster repeated sound-effect playback and less script lookup work in crowded fights. Updating from 0.1.5 requires only the CIA; keep your existing data and saves. Hardware FPS improvement is not yet validated.

**0.1.5 update:** corrected equipped-weapon map icons and added pause-menu Save and Exit. Press Y to open the confirmation, Y to save and return to the world map, or B to cancel. A failed write preserves the previous save and cancels exit. Existing 0.1.4 users only need the new CIA; back up saves and install over the same title, no data recook.

**0.1.4 update:** 467 verified owner-local English text entries, restored map labels, and a fix for false GPU timeouts caused by a backwards clock sample. One confirmed Swamp Village merchant line and other optional/overflow IDs remain unresolved; the reporter still needs to retest the precise freeze. Existing players can install the new CIA and use the [text-only repair](docs/GUIDE.md#text-only-repair-for-existing-players) without a full recook. Earlier magic trail and [audio-only repair](docs/GUIDE.md#audio-repair-for-existing-players) remain available.

## What works in the current build
Native ARM11/PICA200 gameplay via an adapted cc-vita engine. Controller-operated character selection, intro, early combat, map navigation, checkpoint saves/cold reload, pause/resume and clean exit were exercised in Azahar. Sound initialized and tested with owner-local data. See testing for scope and remaining limitations.

## Support
[Discord](https://discord.gg/WD84X5wzyX) | [Report a bug](https://github.com/BryanKAdams/CastleCrashers3DS/issues/new/choose)

Report build, console/emulator, scene and steps. Do not post copyrighted game files, converted data, firmware, saves or keys.

This repository hosts release builds, setup tools in the release ZIP, instructions and support, not the private player source. Development uses extensive AI coding assistance. Thanks to [cc-vita](https://github.com/unclejahjah/cc-vita), [ethteck/castlecrashers](https://github.com/ethteck/castlecrashers) and other upstream contributors. See [third-party notices](THIRD_PARTY_NOTICES.md) and [rights](RIGHTS.md).

Independent fan project. Castle Crashers, its music, art, characters and trademarks belong to The Behemoth or their respective rights holders.
