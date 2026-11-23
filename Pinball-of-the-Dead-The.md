# Pinball of the Dead, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APDP-r0-57578a9edff81079.html)** · **[Save Format Map](Pinball-of-the-Dead-The-Save-map)**

- **Full Release Title:** Pinball of the Dead, The (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `APDP` / `APD`
- **Release Key:** `APDP-r0-57578a9edff81079`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APDP-r0-57578a9edff81079-boot.png) ![Loaded](screenshots/APDP-r0-57578a9edff81079-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinball of the Dead, The Save Map](Pinball-of-the-Dead-The-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/pinball-of-the-dead-the/pinball-of-the-dead-the.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinball-of-the-dead-the/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `2` · **Python-Verified Checksums:** `2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03066e`, `0x05b44a`, `0x071c16`, `0x07f66c` · ARM SWI 0x25 (`0xEF000025`): `0x05718c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
