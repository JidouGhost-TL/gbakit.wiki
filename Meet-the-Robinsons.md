# Meet the Robinsons

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRHP-r0-c259a7dc6c47be37.html)** · **[Save Format Map](Meet-the-Robinsons-Save-map)**

- **Full Release Title:** Meet the Robinsons (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BRHP` / `BRH`
- **Release Key:** `BRHP-r0-c259a7dc6c47be37`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BRHP-r0-c259a7dc6c47be37-boot.png) ![Loaded](screenshots/BRHP-r0-c259a7dc6c47be37-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Meet the Robinsons Save Map](Meet-the-Robinsons-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/meet-the-robinsons/meet-the-robinsons.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/meet-the-robinsons/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `14` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bc75c`, `0x1327e4`, `0x16687e`, `0x2b27c0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
