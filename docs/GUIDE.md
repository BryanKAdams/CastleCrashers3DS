# Castle Crashers 3DS - v0.1.3 experimental beta - early-room fixes

Unofficial native New Nintendo 3DS port by BryanKAdamsTV. Bring your own Steam installation. This is an early public test, not a finished campaign or a hardware-certified release.

## What you need
- New Nintendo 3DS, New 3DS XL or New 2DS XL with homebrew support and FBI. Original 3DS models are not supported.
- Your own compatible Steam Castle Crashers installation; other game revisions are unverified.
- Python 3.11+ with NumPy and FFmpeg available locally. Windows is the tested setup platform. The Python CLI is intended to be portable; macOS/Linux full setup has not been validated.
- At least 2 GB free on your computer and 1 GB free on your FAT32 SD card. Back up your saves first.
- For sound, your own DSP firmware dump if required by your homebrew environment.

## Audio repair for existing players

Already using 0.1.0, 0.1.1 or 0.1.2? Back up your saves, then install the standalone 0.1.3 CIA over the existing application using FBI. Do not uninstall the old title first. The title ID and prepared data format are unchanged. For corrected NPC dialogue, also use the text-only repair below. Audio repair remains optional.
The Setup retains the 0.1.1 audio repair and validates all 46 music tracks and 420 sound effects, including sound_darkjet, sound_cling1 and sound_cling2.
It can rebuild only audio from your own compatible Steam installation in a NEW local folder.
On Windows, run `powershell -File .\Setup.ps1 -AudioOnly`. Or run:

    python setup/setup_castle.py --steam-install "PATH_TO_STEAM_INSTALL" --output "NEW_AUDIO_REPAIR_FOLDER" --audio-only

Review the output, then merge only `3ds/castle-crashers/music` and `3ds/castle-crashers/sfx` into the corresponding folders on the SD card. Back up saves before changing files. No CIA, game extraction, or save data is included in audio-only staging.
The new checks reject missing or invalid audio and never overwrite an existing staging directory.

## Text-only repair for existing players

The updated extractor recovers 44 verified English entries (42 additional Barracks NPC tutorial fields) from a matching owner-local Steam executable. New installs run it automatically if the full English extractor is unsupported. Existing installs need a refreshed strings_en.txt; the CIA alone cannot provide retail dialogue. Item and combat trainer first-page text was visibly restored in the ordinary Azahar gameplay route.

1. Extract the 0.1.3 Setup ZIP. On Windows run `powershell -File .\Setup.ps1 -TextOnly`.
2. Select your own installed Castle Crashers castle.exe and a NEW local output folder. Optionally select your old strings_en.txt to preserve other local rows.
3. Back up the old SD file, then copy only the generated strings_en.txt to 3ds/castle-crashers/. You do not need to recook audio or game data.

Direct Python command (Windows, macOS or Linux):

    python setup/extract_verified_strings.py --exe "PATH_TO_STEAM_INSTALL/castle.exe" --out "NEW_TEXT_FOLDER"

Optionally append --merge-from "PATH_TO_OLD_STRINGS_EN_TXT". Unsupported executable fingerprints and malformed tables are rejected; the tool never overwrites the original or SD files. More original dialogue, including three special magic tutorial entries, is still unresolved.

## Install
1. Extract this entire archive. In Steam, locate Castle Crashers via Properties > Installed Files > Browse.
2. On Windows, run `powershell -File .\Setup.ps1` from the extracted folder, or use the direct command below. If your configuration blocks scripts, use the Python command instead of disabling security.
3. Select your Steam installation and a NEW local staging folder. Setup checks the data, converts your own audio locally and stages the CIA. It refuses existing directories and does not write to your card.
4. Review the generated 3ds/ and cias/ folders. Back up any existing save.dat and merge the folders into the SD card root; never replace an existing save.
5. Insert the SD card into your console while powered off, then install the CIA with FBI and launch from HOME.

Command (from the extracted folder):

    python setup/setup_castle.py --steam-install "PATH_TO_STEAM_INSTALL" --output "NEW_LOCAL_STAGING_FOLDER" --player-cia "Castle-Crashers-3DS.cia" --expected-cia-sha256 4972D8379FBDD82FCF3EE4F777C6508D7176EEF2D29D96E9EE8E22BEE032AC6D

If needed install NumPy with your local Python package manager, and install FFmpeg separately. Python, NumPy, FFmpeg, Steam game files, audio and firmware are not included.

## Controls
Circle Pad/D-pad moves or selects. A joins/confirms, START begins in the lobby. In game: Y light attack, X heavy attack, B jump, A item, L block, R magic, ZL/ZR cycle items. START pauses; A or START resumes, X toggles sound in pause. START+SELECT exits cleanly. On the map, D-pad moves and A enters the highlighted level. Checkpoint saves are not arbitrary mid-level saves.

## Early-room collision hang fix

A targeted Azahar regression stalled the old game thread in a horizontal wall collision callback at tick 900 while audio remained initialized. The updated native horizontal and vertical collision routines reject malformed, nonfinite or excessive group bounds instead of looping indefinitely. Ten injected regression cases returned normally on 0.1.3; the run reached 1,100 ticks. An ordinary 3,400-tick input route crossed Barracks into Royal Hall, killed three enemies, saved, returned to the map and re-entered combat, with zero audio underruns and skipped draws. The exact natural trigger of the community report is not established, so please report further freezes with the room and steps.

## Magic trail fix in 0.1.2

The charge aura now selects the character-specific particle effect and fades after R is released. Green Knight, Pink Knight and Hatty were verified in controller-only Azahar runs with no skipped draws or audio underruns. No hardware test performed.

## Current limitations
Actual owner-local data and the exact matching player CXI were exercised in Azahar. Local conversion produced 233 game packages, four fonts and 466 owner-derived audio files, about 663 MiB. Combat, map navigation, checkpoint save/cold reload and pause/resume were tested. Two 3,400-frame Azahar replays with the complete audio pack recorded 79 effect callbacks per replay, no logged audio unavailability, and no underruns. These replays did not independently reproduce the three specific combat callbacks. No complete campaign or physical console gameplay performance has been verified.

The original title/options flow and much of Remastered's menu/tutorial/story text are incomplete. The optional text extractor rejects unsupported source versions; a version-verified fallback recovers 44 original lobby and Barracks tutorial entries on the matching executable. Missing text and longer loading times are expected. Other revisions and multiplayer are unverified. Keep backups and report reproducible issues.

This CIA is asset-free and has a generic Homebrew icon. Private personalized artwork/music are not distributed. The standalone CIA does not work without locally prepared matching game data. Never share your converted files, audio, firmware or saves.

Support: https://discord.gg/WD84X5wzyX
Updates: https://github.com/BryanKAdams/CastleCrashers3DS/releases

Development uses extensive AI coding assistance. Credit to cc-vita and the other upstream contributors; see THIRD_PARTY_NOTICES.md and licenses/. Independent fan project, not endorsed by The Behemoth or Nintendo.