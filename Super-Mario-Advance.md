# Super Mario Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMAE-r0-d29dec02caacbf44.html)** · **[Save Format Map](Super-Mario-Advance-Save-map)**

- **Full Release Title:** Super Mario Advance (USA, Europe)
- **Game Code / Family:** `AMAE` / `AMA`
- **Release Key:** `AMAE-r0-d29dec02caacbf44`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance Save Map](Super-Mario-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-mario-advance/super-mario-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002398`, `0x002490`, `0x002524` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002778`, `0x002b98`, `0x005e88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b68a2`, `0x1d687a`, `0x232390`, `0x2ace20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
