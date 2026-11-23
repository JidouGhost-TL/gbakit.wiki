# Gauntlet - Dark Legacy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYGE-r0-0e047503cb6cbf83.html)** · **[Save Format Map](Gauntlet-Dark-Legacy-Save-map)**

- **Full Release Title:** Gauntlet - Dark Legacy (USA)
- **Game Code / Family:** `AYGE` / `AYG`
- **Release Key:** `AYGE-r0-0e047503cb6cbf83`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AYGE-r0-0e047503cb6cbf83-boot.png) ![Loaded](screenshots/AYGE-r0-0e047503cb6cbf83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gauntlet - Dark Legacy Save Map](Gauntlet-Dark-Legacy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gauntlet-dark-legacy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000f1c`, `0x000f6c`, `0x014b18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f20`, `0x014d40`, `0x014ea4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4b6940`, `0x515c9c`, `0x66d920`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
