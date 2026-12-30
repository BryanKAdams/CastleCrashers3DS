# Third-party notices (development; package audit pending)

The following credits are supported by the current local development tree and a development player link-map inspection. Recheck against the frozen release binary. No Castle Crashers assets, artwork, game data, or soundtrack may be distributed in the release package.

| Project | Use | Terms |
| --- | --- | --- |
| [cc-vita](https://github.com/unclejahjah/cc-vita), revision d9717a3f98acc62f2231ea799a4689dcb715a96d | Flash engine reference/fork | MIT; Copyright (c) 2026 unclejahjah |
| [libtess2](https://github.com/memononen/libtess2) | Mesh tessellation | SGI Free Software License B 2.0; see upstream and vendored license |
| [stb_image](https://github.com/nothings/stb) | Image-loading dependency | MIT alternative or public domain; MIT copyright 2017 Sean Barrett |
| [ethteck/castlecrashers](https://github.com/ethteck/castlecrashers) | Reference for local owned-game asset unpacker | MIT; Copyright (c) 2022 Ethan Roseman; local adaptation retains exact upstream notice |
| [Aurora](https://github.com/AxioDL/aurora) / 3DS-SDK 0.2.0 native audio | PCM transport and audio device owner | Two linked translation units and headers explicitly SPDX MIT; preserve applicable notices |
| [Citro3D 1.7.1](https://github.com/devkitPro/citro3d/tree/v1.7.1) | Native PICA200 GPU runtime | zlib; copyright 2014–2018 fincs |
| [libctru 2.6.2](https://github.com/devkitPro/libctru/blob/v2.6.2/README.md#license) | 3DS userland runtime | zlib-style terms; retain attribution |
| [GCC runtime libraries](https://gcc.gnu.org/onlinedocs/libstdc%2B%2B/manual/license.html) and devkitARM newlib | C/C++ target runtime | GCC Runtime Library Exception applies to eligible target code; identify exact newlib notices and GCC runtime file exceptions before release |

## SDK linkage qualification

The development link map includes only `pcm_transport.o` and `audio_device_owner.o` from `libaurora3ds_audio.a`. Their exact source files and direct headers are marked MIT; there are no extracted `libpica_native`, `libpica_scene`, `libaurora3ds_sys` or legacy GameCube GX translation objects in that map. The SDK package as a collection includes GPL-licensed code; do not assume every SDK object is MIT. Do not distribute the whole SDK or build toolchain in Setup. No other required notices may be omitted merely because the runtime is native.

Python, NumPy and FFmpeg are owner-installed prerequisites and are not included in the development staging wrapper. The local unpacker is a project adaptation of the public MIT reference. The exact upstream code notice is retained in the private release candidate. Those rights do not include the game's assets, audio, text, executable or firmware.

Pinned target runtime: devkitARM r66, GCC 15.1.0, newlib 4.5.0 (20241231). The candidate includes upstream GCC Runtime Library Exception, GPLv3, newlib COPYING.NEWLIB and libctru notice texts. The development map also extracts 26 libsysbase.a members; the exact upstream newlib 4.5.0 COPYING.LIBGLOSS notice supplies default notices for its libgloss source tree unless an individual file specifies otherwise. The final frozen binary's map confirms the same 26-member libsysbase dependency. The exact devkitARM r66 patch leaves this notice unchanged and the selected source files carry no individual license overrides. The entire pinned COPYING.LIBGLOSS notice is retained in the private setup candidate. Credit Dave Murphy's [2006 libsysbase contribution](https://sourceware.org/legacy-ml/newlib/2006/msg00451.html). The exact Citro3D 1.7.1 and libctru 2.6.2 source license notices were matched against their pinned revisions. The asset-free frozen local candidate has passed container-content verification; no publication has been approved.

Before release, attach the exact license notices and text required by the actually distributed components (including setup dependencies and linked libraries). This file is a provisional attribution list, not a final redistribution grant.
