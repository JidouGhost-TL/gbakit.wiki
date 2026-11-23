# Top Gear GT Championship

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATCE-r0-c0e49cf24be5f95c.html)** · **[Save Format Map](Top-Gear-GT-Championship-Save-map)**

- **Full Release Title:** Top Gear GT Championship (USA)
- **Game Code / Family:** `ATCE` / `ATC`
- **Release Key:** `ATCE-r0-c0e49cf24be5f95c`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Top Gear GT Championship Save Map](Top-Gear-GT-Championship-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/top-gear-gt-championship/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `281` · RLE (`0x30`): `70` · Compressed Pointer Tables: `26` · SDK Save Tags: `EEPROM_V120`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0865e0`, `0x08e380`, `0x0bb3d0`, `0x11f4c2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
