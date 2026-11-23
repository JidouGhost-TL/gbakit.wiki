# Super Mario Advance 2 - Super Mario World

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA2E-r0-63d9fff04c635990.html)** · **[Save Format Map](Super-Mario-Advance-2-Super-Mario-World-Save-map)**

- **Full Release Title:** Super Mario Advance 2 - Super Mario World (USA, Australia)
- **Game Code / Family:** `AA2E` / `AA2`
- **Release Key:** `AA2E-r0-63d9fff04c635990`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 2 - Super Mario World Save Map](Super-Mario-Advance-2-Super-Mario-World-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-2-super-mario-world/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x07e5d8`, `0x07e7d8`, `0x07e7f4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x07e714`, `0x07e98c`, `0x07ec30`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x09dfda`, `0x0e3fc4`, `0x2881d6`, `0x29b2e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
