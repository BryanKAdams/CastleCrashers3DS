# Castle Crashers 3DS - v0.1.2 experimental beta - magic trail fix

Unofficial native New Nintendo 3DS port by BryanKAdamsTV. Bring your own Steam installation. This is an early public test, not a finished campaign or a hardware-certified release.

## What you need
- New Nintendo 3DS, New 3DS XL or New 2DS XL with homebrew support and FBI. Original 3DS models are not supported.
- Your own compatible Steam Castle Crashers installation; other game revisions are unverified.
- Python 3.11+ with NumPy and FFmpeg available locally. Windows is the tested setup platform. The Python CLI is intended to be portable; macOS/Linux full setup has not been validated.
- At least 2 GB free on your computer and 1 GB free on your FAT32 SD card. Back up your saves first.
- For sound, your own DSP firmware dump if required by your homebrew environment.

## Audio repair for existing players

Already using 0.1.0 or 0.1.1? Back up your saves, then install the standalone 0.1.2 CIA over the existing application using FBI. Do not uninstall the old title first. The title ID and prepared data format are unchanged; no need to reconvert game data. If your audio is incomplete, use the repair below.
The Setup retains the 0.1.1 audio repair and validates all 46 music tracks and 420 sound effects, including sound_darkjet, sound_cling1 and sound_cling2.
It can rebuild only audio from your own compatible Steam installation in a NEW local folder.
On Windows, run `powershell -File .\Setup.ps1 -AudioOnly`. Or run:

    python setup/setup_castle.py --steam-install "PATH_TO_STEAM_INSTALL" --output "NEW_AUDIO_REPAIR_FOLDER" --audio-only

Review the output, then merge only `3ds/castle-crashers/music` and `3ds/castle-crashers/sfx` into the corresponding folders on the SD card. Back up saves before changing files. No CIA, game extraction, or save data is included in audio-only staging.
The new checks reject missing or invalid audio and never overwrite an existing staging directory.

## Install
1. Extract this entire archive. In Steam, locate Castle Crashers via Properties > Installed Files > Browse.
2. On Windows, run `powershell -File .\Setup.ps1` from the extracted folder, or use the direct command below. If your configuration blocks scripts, use the Python command instead of disabling security.
3. Select your Steam installation and a NEW local staging folder. Setup checks the data, converts your own audio locally and stages the CIA. It refuses existing directories and does not write to your card.
4. Review the generated 3ds/ and cias/ folders. Back up any existing save.dat and merge the folders into the SD card root; never replace an existing save.
5. Insert the SD card into your console while powered off, then install the CIA with FBI and launch from HOME.

Command (from the extracted folder):

    python setup/setup_castle.py --steam-install "PATH_TO_STEAM_INSTALL" --output "NEW_LOCAL_STAGING_FOLDER" --player-cia "Castle-Crashers-3DS.cia" --expected-cia-sha256 A090BB6BE77C3541C3CE1AA66D50AB7332206E09CBB17B9E639C402580B82EAB

If needed install NumPy with your local Python package manager, and install FFmpeg separately. Python, NumPy, FFmpeg, Steam game files, audio and firmware are not included.

## Controls
Circle Pad/D-pad moves or selects. A joins/confirms, START begins in the lobby. In game: Y light attack, X heavy attack, B jump, A item, L block, R magic, ZL/ZR cycle items. START pauses; A or START resumes, X toggles sound in pause. START+SELECT exits cleanly. On the map, D-pad moves and A enters the highlighted level. Checkpoint saves are not arbitrary mid-level saves.

## Magic trail fix in 0.1.2

The charge aura now selects the character-specific particle effect and fades after R is released. Green Knight, Pink Knight and Hatty were verified in controller-only Azahar runs with no skipped draws or audio underruns. No hardware test performed.

## Current limitations
Actual owner-local data and the exact matching player CXI were exercised in Azahar. Local conversion produced 233 game packages, four fonts and 466 owner-derived audio files, about 663 MiB. Combat, map navigation, checkpoint save/cold reload and pause/resume were tested. Two 3,400-frame Azahar replays with the complete audio pack recorded 79 effect callbacks per replay, no logged audio unavailability, and no underruns. These replays did not independently reproduce the three specific combat callbacks. No complete campaign or physical console gameplay performance has been verified.

The original title/options flow and much of Remastered's menu/tutorial/story text are incomplete. The optional text extractor rejects unsupported source versions; a verified fallback recovers only two original lobby labels on the matching executable. Missing text and longer loading times are expected. Other revisions and multiplayer are unverified. Keep backups and report reproducible issues.

This CIA is asset-free and has a generic Homebrew icon. Private personalized artwork/music are not distributed. The standalone CIA does not work without locally prepared matching game data. Never share your converted files, audio, firmware or saves.

Support: https://discord.gg/WD84X5wzyX
Updates: https://github.com/BryanKAdams/CastleCrashers3DS/releases

Development uses extensive AI coding assistance. Credit to cc-vita and the other upstream contributors; see THIRD_PARTY_NOTICES.md and licenses/. Independent fan project, not endorsed by The Behemoth or Nintendo.