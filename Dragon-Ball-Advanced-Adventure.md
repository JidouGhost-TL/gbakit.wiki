# Dragon Ball - Advanced Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDVE-r0-89a13559f76cf708.html)** · **[Save Format Map](Dragon-Ball-Advanced-Adventure-Save-map)**

- **Full Release Title:** Dragon Ball - Advanced Adventure (USA)
- **Game Code / Family:** `BDVE` / `BDV`
- **Release Key:** `BDVE-r0-89a13559f76cf708`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball - Advanced Adventure Save Map](Dragon-Ball-Advanced-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-advanced-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `235` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004c4`, `0x000660`, `0x000974` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000a24`, `0x0f3da4`, `0x11422c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x786542`, `0x796310`, `0x9dd980`, `0xabd582`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
