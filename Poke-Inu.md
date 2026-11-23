# Poke Inu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTDJ-r0-a9d4e9a0ac5c9d00.html)** · **[Save Format Map](Poke-Inu-Save-map)**

- **Full Release Title:** Poke Inu (Japan)
- **Game Code / Family:** `BTDJ` / `BTD`
- **Release Key:** `BTDJ-r0-a9d4e9a0ac5c9d00`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTDJ-r0-a9d4e9a0ac5c9d00-boot.png) ![Loaded](screenshots/BTDJ-r0-a9d4e9a0ac5c9d00-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Poke Inu Save Map](Poke-Inu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/poke-inu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001c8c`, `0x001cf4`, `0x001d20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002090`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x219df8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a498c`, `0x2e4578`, `0x61f186`, `0x62a89a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
