# Minna de Puyo Puyo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APYJ-r0-c6c5c6d73329d4af.html)** · **[Save Format Map](Minna-de-Puyo-Puyo-Save-map)**

- **Full Release Title:** Minna de Puyo Puyo (Japan) (En,Ja)
- **Game Code / Family:** `APYJ` / `APY`
- **Release Key:** `APYJ-r0-c6c5c6d73329d4af`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APYJ-r0-c6c5c6d73329d4af-boot.png) ![Loaded](screenshots/APYJ-r0-c6c5c6d73329d4af-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna de Puyo Puyo Save Map](Minna-de-Puyo-Puyo-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/minna-de-puyo-puyo/minna-de-puyo-puyo.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-de-puyo-puyo/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `1` · **Python-Verified Checksums:** `3`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01a320`, `0x01a37c`, `0x01a748` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a43c`, `0x01a4a0`, `0x01a50c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0234a2`, `0x30658a`, `0x313c8e`, `0x342aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
