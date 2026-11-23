# DemiKids - Light Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AL4E-r0-ef4c3e3d2147505a.html)** · **[Save Format Map](DemiKids-Light-Version-Save-map)**

- **Full Release Title:** DemiKids - Light Version (USA)
- **Game Code / Family:** `AL4E` / `AL4`
- **Release Key:** `AL4E-r0-ef4c3e3d2147505a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AL4E-r0-ef4c3e3d2147505a-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[DemiKids - Light Version Save Map](DemiKids-Light-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/demikids-light-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1995` · RLE (`0x30`): `0` · Compressed Pointer Tables: `11` · SDK Save Tags: `SRAM_F_V103`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x056c70`, `0x0575f4`, `0x05774c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0e7e88`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2d52a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12893a`, `0x1c0bda`, `0x2f81d8`, `0x340b6c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
