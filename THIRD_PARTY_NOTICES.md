# Third-party notices

Credits for the setup and frozen v0.1.0 player; exact dependency notices are included in licenses/. No Castle Crashers assets, artwork, game data, or soundtrack may be distributed in the release package.

| Project | Use | Terms |
| --- | --- | --- |
| [cc-vita](https://github.com/unclejahjah/cc-vita), revision d9717a3f98acc62f2231ea799a4689dcb715a96d | Flash engine reference/fork | MIT; Copyright (c) 2026 unclejahjah |
| [libtess2](https://github.com/memononen/libtess2) | Mesh tessellation | SGI Free Software License B 2.0; see upstream and vendored license |
| [stb_image](https://github.com/nothings/stb) | Image-loading dependency | MIT alternative or public domain; MIT copyright 2017 Sean Barrett |
| [ethteck/castlecrashers](https://github.com/ethteck/castlecrashers) | Reference for local owned-game asset unpacker | MIT; Copyright (c) 2022 Ethan Roseman; exact notice included |
| [Aurora](https://github.com/AxioDL/aurora) / 3DS-SDK 0.2.0 native audio | PCM transport and audio device owner | Two linked translation units and headers explicitly SPDX MIT; preserve applicable notices |
| [Citro3D 1.7.1](https://github.com/devkitPro/citro3d/tree/v1.7.1) | Native PICA200 GPU runtime | zlib; copyright 2014–2018 fincs |
| [libctru 2.6.2](https://github.com/devkitPro/libctru/blob/v2.6.2/README.md#license) | 3DS userland runtime | zlib-style terms; retain attribution |
| [GCC runtime libraries](https://gcc.gnu.org/onlinedocs/libstdc%2B%2B/manual/license.html) and devkitARM newlib | C/C++ target runtime | GCC Runtime Library Exception applies to eligible target code; identify exact newlib notices and GCC runtime file exceptions before release |

## SDK linkage qualification

The development link map includes only `pcm_transport.o` and `audio_device_owner.o` from `libaurora3ds_audio.a`. Their exact source files and direct headers are marked MIT; there are no extracted `libpica_native`, `libpica_scene`, `libaurora3ds_sys` or legacy GameCube GX translation objects in that map. The SDK package as a collection includes GPL-licensed code; do not assume every SDK object is MIT. Do not distribute the whole SDK or build toolchain in Setup. No other required notices may be omitted merely because the runtime is native.

Python, NumPy and FFmpeg are owner-installed prerequisites and are not included in the development staging wrapper.

The local unpack helper is a NumPy implementation adapted from the public MIT reference and credits it in its header. The public reference's license text is retained. The release layout also retains cc-vita's MIT notice for its unmodified optional string extractor. Neither license grants rights to retail game data, music, text, executable, or firmware.

The exact target compiler is devkitARM r66/GCC 15.1.0 and newlib 4.5.0 (20241231). Retain the full upstream GCC Runtime Library Exception 3.1, GPLv3 license text, and newlib 4.5.0 COPYING.NEWLIB; these notices describe dependencies, not licensing of the port itself. The development link map extracts 26 libsysbase.a members from devkitARM's patched newlib. The specific r66 patch is `dkarm-eabi/patches/newlib-4.5.0.20241231.patch` ([official upstream](https://github.com/devkitPro/buildscripts/blob/devkitARM_r66/dkarm-eabi/patches/newlib-4.5.0.20241231.patch)). The exact pinned upstream newlib-4.5.0 COPYING.LIBGLOSS notice explicitly supplies the default copyright/license notices for the libgloss subdirectory unless a file specifies another license. The r66 patch does not modify that notice and none of the 26 selected libsysbase C files contains an individual license override. Its GPL-with-exception section covers named non-ARM targets, not these ARM11 members. The full pinned notice is included. Credit Dave Murphy for the historical libsysbase contribution (https://sourceware.org/legacy-ml/newlib/2006/msg00451.html). The frozen binary map confirms the same MIT SDK members and 26 libsysbase members. Runtime archive debug-path versions identified libctru 2.6.2 and Citro3D 1.7.1; notice texts retained from those exact releases. The default libgloss notice applies to the selected members and is included; final publication remains a separate decision.

Before release, attach the exact license notices and text required by the actually distributed components (including setup dependencies and linked libraries). This file is a provisional attribution list, not a final redistribution grant.
