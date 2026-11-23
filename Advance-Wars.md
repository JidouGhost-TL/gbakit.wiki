# Advance Wars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWRP-r0-9cc6db0832d7b725.html)** · **[Save Format Map](Advance-Wars-Save-map)**

- **Full Release Title:** Advance Wars (Europe) (En,Fr,De,Es)
- **Game Code / Family:** `AWRP` / `AWR`
- **Release Key:** `AWRP-r0-9cc6db0832d7b725`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Wars Save Map](Advance-Wars-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars/advance-wars.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `2` · **Python-Verified Checksums:** `2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030174`, `0x030228`, `0x030284` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0304d8`, `0x06aa20`, `0x06aa84`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a1a2`, `0x0f615c`, `0x252cde`, `0x259aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
