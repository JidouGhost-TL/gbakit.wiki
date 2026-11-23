# Yu-Gi-Oh! Double Pack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BY2E-r0-b86546b5c52316d9.html)** · **[Save Format Map](Yu-Gi-Oh-Double-Pack-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Double Pack (USA)
- **Game Code / Family:** `BY2E` / `BY2`
- **Release Key:** `BY2E-r0-b86546b5c52316d9`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BY2E-r0-b86546b5c52316d9-boot.png) ![Loaded](screenshots/BY2E-r0-b86546b5c52316d9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Double Pack Save Map](Yu-Gi-Oh-Double-Pack-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-double-pack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1634` · RLE (`0x30`): `0` · Compressed Pointer Tables: `8` · SDK Save Tags: `SRAM_F_V102`, `SRAM_F_V102`, `SRAM_F_V102`, `SRAM_V112`, `SRAM_F_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0c0908`, `0x0c0990`, `0x0c240c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0c0910`, `0x0c09b4`, `0x0c250c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1064ba`, `0x1135ba`, `0x17fa84`, `0x37b0f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
