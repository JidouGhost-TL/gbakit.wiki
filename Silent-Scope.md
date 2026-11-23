# Silent Scope

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIPE-r0-256e139f304ded2e.html)** · **[Save Format Map](Silent-Scope-Save-map)**

- **Full Release Title:** Silent Scope (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AIPE` / `AIP`
- **Release Key:** `AIPE-r0-256e139f304ded2e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Silent Scope Save Map](Silent-Scope-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/silent-scope/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04afa8`, `0x04b010`, `0x04b03c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04b570`, `0x04b718`, `0x04b77c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x056e42`, `0x699c0a`, `0x69a538`, `0x72615c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
