# Super Puzzle Fighter II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZ8E-r0-194344d6cc2b03d7.html)** · **[Save Format Map](Super-Puzzle-Fighter-II-Save-map)**

- **Full Release Title:** Super Puzzle Fighter II (USA)
- **Game Code / Family:** `AZ8E` / `AZ8`
- **Release Key:** `AZ8E-r0-194344d6cc2b03d7`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZ8E-r0-194344d6cc2b03d7-boot.png) ![Loaded](screenshots/AZ8E-r0-194344d6cc2b03d7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Puzzle Fighter II Save Map](Super-Puzzle-Fighter-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-puzzle-fighter-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `156` · RLE (`0x30`): `25` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11f606`, `0x155864`, `0x17fe54`, `0x2168ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
