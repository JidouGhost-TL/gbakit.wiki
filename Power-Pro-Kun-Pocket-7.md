# Power Pro Kun Pocket 7

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP7J-r0-54fe895a178b51c6.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-7-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 7 (Japan)
- **Game Code / Family:** `BP7J` / `BP7`
- **Release Key:** `BP7J-r0-54fe895a178b51c6`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BP7J-r0-54fe895a178b51c6-boot.png) ![Loaded](screenshots/BP7J-r0-54fe895a178b51c6-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 7 Save Map](Power-Pro-Kun-Pocket-7-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-7/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006308`, `0x006330`, `0x006390` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006804`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x725fa8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x72587c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x726104`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3d0c20`, `0x49e326`, `0x7c85b6`, `0x7fcac4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
