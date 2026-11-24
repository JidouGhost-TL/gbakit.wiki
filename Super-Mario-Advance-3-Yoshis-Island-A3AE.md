# Super Mario Advance 3 - Yoshi's Island

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3AE-r0-a8bb331a6f0ff7af.html)** · **[Save Format Map](Super-Mario-Advance-3-Yoshis-Island-A3AE-Save-map)**

- **Full Release Title:** Super Mario Advance 3 - Yoshi's Island (USA)
- **Game Code / Family:** `A3AE` / `A3A`
- **Release Key:** `A3AE-r0-a8bb331a6f0ff7af`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Mario Advance 3 - Yoshi's Island Save Map](Super-Mario-Advance-3-Yoshis-Island-A3AE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-3-yoshis-island-a3ae/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x10f518`, `0x10f718`, `0x10f734` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x10f654`, `0x10f8cc`, `0x10fb78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12f6d6`, `0x21260c`, `0x247366`, `0x2684ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
