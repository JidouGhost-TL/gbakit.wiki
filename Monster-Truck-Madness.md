# Monster Truck Madness

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMTE-r0-0785bd8b0caf4560.html)** · **[Save Format Map](Monster-Truck-Madness-Save-map)**

- **Full Release Title:** Monster Truck Madness (USA, Europe)
- **Game Code / Family:** `BMTE` / `BMT`
- **Release Key:** `BMTE-r0-0785bd8b0caf4560`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMTE-r0-0785bd8b0caf4560-boot.png) ![Loaded](screenshots/BMTE-r0-0785bd8b0caf4560-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Truck Madness Save Map](Monster-Truck-Madness-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-truck-madness/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26d21c`, `0x39736e`, `0x3b119c`, `0x3b42ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
