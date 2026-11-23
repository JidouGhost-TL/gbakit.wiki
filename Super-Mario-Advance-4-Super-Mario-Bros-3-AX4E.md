# Super Mario Advance 4 - Super Mario Bros. 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AX4E-r0-d99f8e5288b9ae17.html)** · **[Save Format Map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E-Save-map)**

- **Full Release Title:** Super Mario Advance 4 - Super Mario Bros. 3 (USA)
- **Game Code / Family:** `AX4E` / `AX4`
- **Release Key:** `AX4E-r0-d99f8e5288b9ae17`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 1M`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 4 - Super Mario Bros. 3 Save Map](Super-Mario-Advance-4-Super-Mario-Bros-3-AX4E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-4-super-mario-bros-3-ax4e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `317` · RLE (`0x30`): `0` · Compressed Pointer Tables: `18` · SDK Save Tags: `FLASH1M_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0a847c`, `0x0a86f0`, `0x0a8774` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0a8664`, `0x0a86ec`, `0x0a8770`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e6d92`, `0x115520`, `0x2ea81e`, `0x333422` · ARM SWI 0x25 (`0xEF000025`): `0x3b0388`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
