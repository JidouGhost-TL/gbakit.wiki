# Power Pro Kun Pocket 6

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BP6J-r0-65f994ecf0353ebe.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-6-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 6 (Japan)
- **Game Code / Family:** `BP6J` / `BP6`
- **Release Key:** `BP6J-r0-65f994ecf0353ebe`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BP6J-r0-65f994ecf0353ebe-boot.png) ![Loaded](screenshots/BP6J-r0-65f994ecf0353ebe-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 6 Save Map](Power-Pro-Kun-Pocket-6-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-6/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00585c`, `0x005880`, `0x0058e0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d54`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x763e0c`, `0x7adccc`, `0x7d3b30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
