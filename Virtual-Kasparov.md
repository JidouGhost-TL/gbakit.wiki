# Virtual Kasparov

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVKP-r0-ab7cfe91d9a1f64b.html)** · **[Save Format Map](Virtual-Kasparov-Save-map)**

- **Full Release Title:** Virtual Kasparov (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AVKP` / `AVK`
- **Release Key:** `AVKP-r0-ab7cfe91d9a1f64b`
- **Engine / SDK Community:** `comm-042`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AVKP-r0-ab7cfe91d9a1f64b-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Virtual Kasparov Save Map](Virtual-Kasparov-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/virtual-kasparov/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01ea30`, `0x01ea5c`, `0x01ec9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01edb8`, `0x01ee1c`, `0x01ee88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x048572`, `0x0a09b8`, `0x11e676`, `0x25587e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
