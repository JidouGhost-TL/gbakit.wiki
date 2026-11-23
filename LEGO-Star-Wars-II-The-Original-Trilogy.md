# LEGO Star Wars II - The Original Trilogy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BL7E-r0-74b44acfe3b55d4f.html)** · **[Save Format Map](LEGO-Star-Wars-II-The-Original-Trilogy-Save-map)**

- **Full Release Title:** LEGO Star Wars II - The Original Trilogy (USA)
- **Game Code / Family:** `BL7E` / `BL7`
- **Release Key:** `BL7E-r0-74b44acfe3b55d4f`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BL7E-r0-74b44acfe3b55d4f-boot.png) ![Loaded](screenshots/BL7E-r0-74b44acfe3b55d4f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Star Wars II - The Original Trilogy Save Map](LEGO-Star-Wars-II-The-Original-Trilogy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-star-wars-ii-the-original-trilogy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `591` · RLE (`0x30`): `178` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0de9a4`, `0x0f1ae6`, `0x0f1b92`, `0x128812`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
