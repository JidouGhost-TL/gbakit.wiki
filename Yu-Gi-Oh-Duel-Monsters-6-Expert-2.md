# Yu-Gi-Oh! Duel Monsters 6 Expert 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY6J-r0-6b75a36a9da1d157.html)** · **[Save Format Map](Yu-Gi-Oh-Duel-Monsters-6-Expert-2-Save-map)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 6 Expert 2 (Japan)
- **Game Code / Family:** `AY6J` / `AY6`
- **Release Key:** `AY6J-r0-6b75a36a9da1d157`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AY6J-r0-6b75a36a9da1d157-boot.png) ![Loaded](screenshots/AY6J-r0-6b75a36a9da1d157-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Yu-Gi-Oh! Duel Monsters 6 Expert 2 Save Map](Yu-Gi-Oh-Duel-Monsters-6-Expert-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/yu-gi-oh-duel-monsters-6-expert-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01f128`, `0x075364`, `0x07697c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x079540`, `0x07cb34`, `0x07cb64`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
