# Castle Crashers 3DS

**Unofficial native New Nintendo 3DS port by BryanKAdamsTV.**

[Download experimental beta v0.1.3](https://github.com/BryanKAdams/CastleCrashers3DS/releases/tag/v0.1.3) | [Setup guide](docs/GUIDE.md) | [Testing](docs/TESTING.md) | [Discord](https://discord.gg/WD84X5wzyX)

> Early public test: real gameplay tested in Azahar, not yet verified on a physical console. Expect missing original dialogue, incomplete menus, slow loads and other bugs. A complete campaign is not validated.

## What you need
- Homebrewed **New** Nintendo 3DS, New 3DS XL or New 2DS XL with FBI. Original 3DS models are not supported.
- Your own compatible Steam copy of Castle Crashers.
- Python 3.11+, NumPy and FFmpeg, installed separately. Windows setup tested; macOS/Linux CLI intended but unverified.
- FAT32 SD card, at least 1 GB free, and backups of existing saves.

Download the Setup ZIP (recommended). Its asset-free CIA comes with local data conversion scripts. The separate CIA is only for users who already have matching prepared data. Follow the guide to convert your own installation; no game files are included.

**0.1.3 early-room update:** prevents an indefinite native collision loop and expands owner-local Barracks NPC tutorial text. Update the CIA and run the [text-only repair](docs/GUIDE.md#text-only-repair-for-existing-players) for existing installs; no complete recook required. Magic trail and [audio-only repair](docs/GUIDE.md#audio-repair-for-existing-players) remain available.

## What works in the current build
Native ARM11/PICA200 gameplay via an adapted cc-vita engine. Controller-operated character selection, intro, early combat, map navigation, checkpoint saves/cold reload, pause/resume and clean exit were exercised in Azahar. Sound initialized and tested with owner-local data. See testing for scope and remaining limitations.

## Support
[Discord](https://discord.gg/WD84X5wzyX) | [Report a bug](https://github.com/BryanKAdams/CastleCrashers3DS/issues/new/choose)

Report build, console/emulator, scene and steps. Do not post copyrighted game files, converted data, firmware, saves or keys.

This repository hosts release builds, setup tools in the release ZIP, instructions and support, not the private player source. Development uses extensive AI coding assistance. Thanks to [cc-vita](https://github.com/unclejahjah/cc-vita), [ethteck/castlecrashers](https://github.com/ethteck/castlecrashers) and other upstream contributors. See [third-party notices](THIRD_PARTY_NOTICES.md) and [rights](RIGHTS.md).

Independent fan project. Castle Crashers, its music, art, characters and trademarks belong to The Behemoth or their respective rights holders.