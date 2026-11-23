# Mother 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3UJ-r0-d0f76a5a75454793.html)** · **[Save Format Map](Mother-3-Save-map)**

- **Full Release Title:** Mother 3 (Japan)
- **Game Code / Family:** `A3UJ` / `A3U`
- **Release Key:** `A3UJ-r0-d0f76a5a75454793`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A3UJ-r0-d0f76a5a75454793-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mother 3 Save Map](Mother-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mother-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `17` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `5122` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e8272`, `0x1eabf2`, `0x40cfa6`, `0x45e3e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
