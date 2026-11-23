# Zooo - Action Puzzle Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMZP-r0-a63b6ee26bd341c3.html)** · **[Save Format Map](Zooo-Action-Puzzle-Game-Save-map)**

- **Full Release Title:** Zooo - Action Puzzle Game (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BMZP` / `BMZ`
- **Release Key:** `BMZP-r0-a63b6ee26bd341c3`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BMZP-r0-a63b6ee26bd341c3-boot.png) ![Loaded](screenshots/BMZP-r0-a63b6ee26bd341c3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Zooo - Action Puzzle Game Save Map](Zooo-Action-Puzzle-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/zooo-action-puzzle-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2936` · RLE (`0x30`): `0` · Compressed Pointer Tables: `39` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06580e`, `0x105ba6`, `0x3a4094`, `0x491648`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
