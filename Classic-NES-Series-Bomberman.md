# Classic NES Series - Bomberman

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FBME-r0-9ea8196d7bffbdbe.html)** · **[Save Format Map](Classic-NES-Series-Bomberman-Save-map)**

- **Full Release Title:** Classic NES Series - Bomberman (USA, Europe)
- **Game Code / Family:** `FBME` / `FBM`
- **Release Key:** `FBME-r0-9ea8196d7bffbdbe`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Bomberman Save Map](Classic-NES-Series-Bomberman-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-bomberman/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x028964`, `0x044ce0`, `0x06e4be`, `0x098f22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
