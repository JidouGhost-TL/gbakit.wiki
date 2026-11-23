# Breath of Fire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABFE-r0-3289aec193497c86.html)** · **[Save Format Map](Breath-of-Fire-Save-map)**

- **Full Release Title:** Breath of Fire (USA)
- **Game Code / Family:** `ABFE` / `ABF`
- **Release Key:** `ABFE-r0-3289aec193497c86`
- **Engine / SDK Community:** `comm-067`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ABFE-r0-3289aec193497c86-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Breath of Fire Save Map](Breath-of-Fire-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/breath-of-fire/breath-of-fire.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/breath-of-fire/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09b980`, `0x09dcac`, `0x09df24` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09df1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
