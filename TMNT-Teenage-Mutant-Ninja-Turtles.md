# TMNT - Teenage Mutant Ninja Turtles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEXP-r0-405d0922e27b1448.html)** · **[Save Format Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**

- **Full Release Title:** TMNT - Teenage Mutant Ninja Turtles (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BEXP` / `BEX`
- **Release Key:** `BEXP-r0-405d0922e27b1448`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BEXP-r0-405d0922e27b1448-boot.png) ![Loaded](screenshots/BEXP-r0-405d0922e27b1448-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TMNT - Teenage Mutant Ninja Turtles Save Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tmnt-teenage-mutant-ninja-turtles/tmnt-teenage-mutant-ninja-turtles.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tmnt-teenage-mutant-ninja-turtles/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f013e`, `0x11a90e`, `0x11a932`, `0x14fb34`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
