# Franklin the Turtle

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFKP-r2-a34ed93e2c398c50.html)** · **[Save Format Map](Franklin-the-Turtle-Save-map)**

- **Full Release Title:** Franklin the Turtle (Europe) (En,Fr,De,Es,It,Sv,No,Da,Fi) (Rev 2)
- **Game Code / Family:** `BFKP` / `BFK`
- **Release Key:** `BFKP-r2-a34ed93e2c398c50`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BFKP-r2-a34ed93e2c398c50-boot.png) ![Loaded](screenshots/BFKP-r2-a34ed93e2c398c50-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Franklin the Turtle Save Map](Franklin-the-Turtle-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/franklin-the-turtle/franklin-the-turtle.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/franklin-the-turtle/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `7` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079994`, `0x07a556`, `0x149bd0`, `0x14bea2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
