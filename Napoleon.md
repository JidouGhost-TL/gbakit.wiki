# Napoleon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANPJ-r0-fd230c3d7f85b3b1.html)** · **[Save Format Map](Napoleon-Save-map)**

- **Full Release Title:** Napoleon (Japan)
- **Game Code / Family:** `ANPJ` / `ANP`
- **Release Key:** `ANPJ-r0-fd230c3d7f85b3b1`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Napoleon Save Map](Napoleon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/napoleon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002c04`, `0x002c70`, `0x002e20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0035e8`, `0x071cdc`, `0x073b74`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1cfa74`, `0x331adc`, `0x69780c`, `0x69cd60`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
