# Dogz - Fashion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFEP-r0-bb5f803c69ec7f31.html)** · **[Save Format Map](Dogz-Fashion-Save-map)**

- **Full Release Title:** Dogz - Fashion (Europe)
- **Game Code / Family:** `BFEP` / `BFE`
- **Release Key:** `BFEP-r0-bb5f803c69ec7f31`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFEP-r0-bb5f803c69ec7f31-boot.png) ![Loaded](screenshots/BFEP-r0-bb5f803c69ec7f31-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dogz - Fashion Save Map](Dogz-Fashion-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dogz-fashion/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e298`, `0x00e318`, `0x00e344` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00e6a4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1a1ca0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x073068`, `0x116840`, `0x16146e`, `0x1da3ca`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
