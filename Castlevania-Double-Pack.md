# Castlevania Double Pack

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BXKE-r0-0471c34b0e30321e.html)** · **[Save Format Map](Castlevania-Double-Pack-Save-map)**

- **Full Release Title:** Castlevania Double Pack (USA)
- **Game Code / Family:** `BXKE` / `BXK`
- **Release Key:** `BXKE-r0-0471c34b0e30321e`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BXKE-r0-0471c34b0e30321e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania Double Pack Save Map](Castlevania-Double-Pack-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-double-pack/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1170` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_F_V102`, `SRAM_F_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x8d7970`, `0x8d799c`, `0x8d7bfc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x8d7d10`, `0xdeebd8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x23d394`, `0x2764f2`, `0x2a303e`, `0x41f73a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
