# Rockman & Forte

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFCJ-r0-1065d6e3945cfb37.html)** · **[Save Format Map](Rockman-and-Forte-Save-map)**

- **Full Release Title:** Rockman & Forte (Japan)
- **Game Code / Family:** `AFCJ` / `AFC`
- **Release Key:** `AFCJ-r0-1065d6e3945cfb37`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AFCJ-r0-1065d6e3945cfb37-boot.png) ![Loaded](screenshots/AFCJ-r0-1065d6e3945cfb37-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rockman & Forte Save Map](Rockman-and-Forte-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rockman-and-forte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15f914`, `0x199ccc`, `0x19e610`, `0x1a3086`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
