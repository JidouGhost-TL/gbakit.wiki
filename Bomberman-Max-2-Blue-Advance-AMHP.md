# Bomberman Max 2 - Blue Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMHP-r0-84c73c0d0f0c68fe.html)** · **[Save Format Map](Bomberman-Max-2-Blue-Advance-AMHP-Save-map)**

- **Full Release Title:** Bomberman Max 2 - Blue Advance (Europe) (En,Fr,De)
- **Game Code / Family:** `AMHP` / `AMH`
- **Release Key:** `AMHP-r0-84c73c0d0f0c68fe`
- **Engine / SDK Community:** `comm-079`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AMHP-r0-84c73c0d0f0c68fe-boot.png) ![Loaded](screenshots/AMHP-r0-84c73c0d0f0c68fe-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bomberman Max 2 - Blue Advance Save Map](Bomberman-Max-2-Blue-Advance-AMHP-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bomberman-max-2-blue-advance-amhp/bomberman-max-2-blue-advance-amhp.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bomberman-max-2-blue-advance-amhp/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000c1c`, `0x000e70`, `0x000ecc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f8c`, `0x000ff0`, `0x00105c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x078e1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06b892`, `0x1b4bd4`, `0x2a550e`, `0x2cb45c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
