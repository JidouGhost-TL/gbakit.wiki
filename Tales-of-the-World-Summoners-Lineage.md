# Tales of the World - Summoner's Lineage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9PJ-r0-b41c293fc0ed6111.html)** · **[Save Format Map](Tales-of-the-World-Summoners-Lineage-Save-map)**

- **Full Release Title:** Tales of the World - Summoner's Lineage (Japan)
- **Game Code / Family:** `A9PJ` / `A9P`
- **Release Key:** `A9PJ-r0-b41c293fc0ed6111`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9PJ-r0-b41c293fc0ed6111-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tales of the World - Summoner's Lineage Save Map](Tales-of-the-World-Summoners-Lineage-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tales-of-the-world-summoners-lineage/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `7705` · RLE (`0x30`): `0` · Compressed Pointer Tables: `272` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001564`, `0x001990`, `0x001ac8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x4f06ec`, `0x4f174c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b6a8e`, `0x0c337c`, `0x0e9020`, `0x127360`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
