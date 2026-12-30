# Castle Crashers 3DS — development setup guide

[Home](../README.md) · [Testing](TESTING.md) · [Status](../CHANGELOG.md)

This is a **planned setup workflow**, not a download or an installation guarantee. Wait for an approved release before trying to install a player.

## Before setup

- A New 3DS, New 3DS XL or New 2DS XL with homebrew support. Original models are outside the current target; exact player support will be confirmed with release evidence.
- Use Steam's **Library → Castle Crashers → Properties → Installed Files → Browse** to locate your own installation. Do not use files obtained from other people. Other revisions may not be compatible.
- Back up the SD card and any existing save files. Select a new output directory that does not already exist on the computer.
- The proposed setup creates files locally from your own installation; it is not a download of game files. It needs no Steam login details or signing keys.

- For audio, the console or emulator needs its own legitimate DSP firmware dump in `3ds/dspfirm.cdc` if required by the user’s homebrew environment. The setup package will never include this firmware.
- The current development staging wrapper has been tested locally on the owner's own Steam installation. The optional English text extractor does not support this Remastered executable's menu table; it reports an unavailable text table rather than generating guessed text. It is not available to players yet. The development workflow uses Python, NumPy and a locally installed FFmpeg.

## Proposed Setup and installation workflow

1. Download a future approved setup package from this repository's Releases page. Verify the published checksum for that package.
2. Extract all of Setup and select the local Steam installation. Setup will validate the expected package layout and generate the prepared data in a new folder.
3. Review the prepared output. Only after a successful conversion, copy the generated `3ds/` and `cias/` folders to the SD card's root. Never delete or overwrite existing saves. 
4. With the console powered off, reinsert the SD card and use FBI to install the approved player CIA. Never use the diagnostic build or install an unsigned package from an unknown source.
5. Launch the player and follow the version-specific controls and save instructions in the release notes.

The expected SD layout is:

```text
sdmc:/3ds/castle-crashers/
  bsps/
  game/
  levels/
  fonts/
  cooked/             (optional local cache, if supported)
  music/              (owner-derived PCM16, stereo, 32 kHz)
  sfx/                (owner-derived PCM16, stereo, 32 kHz)
  strings_en.txt      (optional verified owner-extracted English text)
  save.dat            (player data; never overwrite during updates)
sdmc:/cias/
  Castle-Crashers-3DS.cia  (future approved player, not diagnostic)
```

The current development player supports loading uncooked data, at a performance cost. The tested local staging consumed approximately 663 MiB including the development CIA and converted audio. Final beta packaging and storage requirements are not finalized.

## Troubleshooting and reports

Do not disable security software to run a downloaded file. If setup cannot find the expected local data layout or rejects the game revision, stop and report the error via [Discord](https://discord.gg/WD84X5wzyX) or the repository's issue form, after beta release.

Record the player version, exact console model (or emulator version), game version, scene, display/audio settings, and steps to reproduce. Never attach game files, music, save files, personal paths, or identifying information.
