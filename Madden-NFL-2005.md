# Madden NFL 2005

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMFE-r0-01a800c3f736041f.html)** · **[Save Format Map](Madden-NFL-2005-Save-map)**

- **Full Release Title:** Madden NFL 2005 (USA)
- **Game Code / Family:** `BMFE` / `BMF`
- **Release Key:** `BMFE-r0-01a800c3f736041f`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BMFE-r0-01a800c3f736041f-boot.png) ![Loaded](screenshots/BMFE-r0-01a800c3f736041f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2005 Save Map](Madden-NFL-2005-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2005/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0004fc`, `0x0005b4`, `0x000674` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3bfaac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fc9ee`, `0x101344`, `0x1ca5ee`, `0x1ca5f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
