# Power Pro Kun Pocket 1, 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8PJ-r0-6e5830a7c3855462.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-1-2-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 1, 2 (Japan)
- **Game Code / Family:** `B8PJ` / `B8P`
- **Release Key:** `B8PJ-r0-6e5830a7c3855462`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B8PJ-r0-6e5830a7c3855462-boot.png) ![Loaded](screenshots/B8PJ-r0-6e5830a7c3855462-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 1, 2 Save Map](Power-Pro-Kun-Pocket-1-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-1-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005ff8`, `0x00601c`, `0x00607c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0064f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x726a44`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x726318`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x726ba0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x485c20`, `0x769e98`, `0x7b3b48`, `0x7d95d8` · ARM SWI 0x25 (`0xEF000025`): `0x241ed0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
