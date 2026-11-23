# Derby Stallion Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8PJ-r0-7c9d6f6db5b655b2.html)** · **[Save Format Map](Derby-Stallion-Advance-Save-map)**

- **Full Release Title:** Derby Stallion Advance (Japan)
- **Game Code / Family:** `A8PJ` / `A8P`
- **Release Key:** `A8PJ-r0-7c9d6f6db5b655b2`
- **Engine / SDK Community:** `comm-063`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A8PJ-r0-7c9d6f6db5b655b2-boot.png) ![Live VRAM Tiles](screenshots/A8PJ-r0-7c9d6f6db5b655b2-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Derby Stallion Advance Save Map](Derby-Stallion-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/derby-stallion-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1545` · RLE (`0x30`): `0` · Compressed Pointer Tables: `14` · SDK Save Tags: `FLASH_V126`
- **Live mGBA VRAM/PRAM Probe (600f):** `842` non-zero tiles · `24` active palettes · VRAM ROM matches: `0/105` · PRAM ROM matches: `0/4`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012cb4`, `0x012d3c`, `0x012d68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0130ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07eb28`, `0x07ee80`, `0x09112e`, `0x0f194e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
