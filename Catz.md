# Catz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AN3E-r0-3e1b7c2bb3d7ab5d.html)** · **[Save Format Map](Catz-Save-map)**

- **Full Release Title:** Catz (USA, Europe)
- **Game Code / Family:** `AN3E` / `AN3`
- **Release Key:** `AN3E-r0-3e1b7c2bb3d7ab5d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AN3E-r0-3e1b7c2bb3d7ab5d-boot.png) ![Loaded](screenshots/AN3E-r0-3e1b7c2bb3d7ab5d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Catz Save Map](Catz-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/catz/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3` · RLE (`0x30`): `250` · Compressed Pointer Tables: `23` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00163c`, `0x0016a4`, `0x0016d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001a44`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
