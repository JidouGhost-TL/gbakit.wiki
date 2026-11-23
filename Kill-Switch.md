# Kill Switch

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKHP-r0-75fadb803e577dc3.html)** · **[Save Format Map](Kill-Switch-Save-map)**

- **Full Release Title:** Kill Switch (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BKHP` / `BKH`
- **Release Key:** `BKHP-r0-75fadb803e577dc3`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKHP-r0-75fadb803e577dc3-boot.png) ![Loaded](screenshots/BKHP-r0-75fadb803e577dc3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kill Switch Save Map](Kill-Switch-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kill-switch/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12fda0`, `0x132b7c`, `0x13b158`, `0x1b2b1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
