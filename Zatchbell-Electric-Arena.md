# Zatchbell! - Electric Arena

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4GE-r0-64f09e7100c57340.html)** · **[Save Format Map](Zatchbell-Electric-Arena-Save-map)**

- **Full Release Title:** Zatchbell! - Electric Arena (USA)
- **Game Code / Family:** `A4GE` / `A4G`
- **Release Key:** `A4GE-r0-64f09e7100c57340`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4GE-r0-64f09e7100c57340-boot.png) ![Loaded](screenshots/A4GE-r0-64f09e7100c57340-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zatchbell! - Electric Arena Save Map](Zatchbell-Electric-Arena-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zatchbell-electric-arena/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `56` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0006f4`, `0x00073c`, `0x000990` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ab0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18158c`, `0x1817d0`, `0x1f8a94`, `0x208ede`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
