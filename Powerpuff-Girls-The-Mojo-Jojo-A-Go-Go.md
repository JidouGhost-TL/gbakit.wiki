# Powerpuff Girls, The - Mojo Jojo A-Go-Go

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APTP-r0-1a4e89c2c79f774e.html)** · **[Save Format Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**

- **Full Release Title:** Powerpuff Girls, The - Mojo Jojo A-Go-Go (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `APTP` / `APT`
- **Release Key:** `APTP-r0-1a4e89c2c79f774e`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APTP-r0-1a4e89c2c79f774e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Powerpuff Girls, The - Mojo Jojo A-Go-Go Save Map](Powerpuff-Girls-The-Mojo-Jojo-A-Go-Go-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/powerpuff-girls-the-mojo-jojo-a-go-go/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04d830`, `0x04d890`, `0x04daa8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x3fe294`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d75e4`, `0x0f9272`, `0x0fe116`, `0x16cc4c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
