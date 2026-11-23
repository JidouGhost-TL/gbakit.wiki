# Classic NES Series - Excitebike

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FEBE-r0-6c89e0e30f355a47.html)** · **[Save Format Map](Classic-NES-Series-Excitebike-Save-map)**

- **Full Release Title:** Classic NES Series - Excitebike (USA, Europe)
- **Game Code / Family:** `FEBE` / `FEB`
- **Release Key:** `FEBE-r0-6c89e0e30f355a47`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FEBE-r0-6c89e0e30f355a47-boot.png) ![Loaded](screenshots/FEBE-r0-6c89e0e30f355a47-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Excitebike Save Map](Classic-NES-Series-Excitebike-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-excitebike/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x035424`, `0x072b74`, `0x09e0a6`, `0x0a1f5c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
