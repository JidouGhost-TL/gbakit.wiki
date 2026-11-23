# Bomberman Max 2 - Red Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMYP-r0-3fff7d76166a9cc8.html)** · **[Save Format Map](Bomberman-Max-2-Red-Advance-Save-map)**

- **Full Release Title:** Bomberman Max 2 - Red Advance (Europe) (En,Fr,De)
- **Game Code / Family:** `AMYP` / `AMY`
- **Release Key:** `AMYP-r0-3fff7d76166a9cc8`
- **Engine / SDK Community:** `comm-079`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AMYP-r0-3fff7d76166a9cc8-boot.png) ![Loaded](screenshots/AMYP-r0-3fff7d76166a9cc8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bomberman Max 2 - Red Advance Save Map](Bomberman-Max-2-Red-Advance-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bomberman-max-2-red-advance/bomberman-max-2-red-advance.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bomberman-max-2-red-advance/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `4` · **Python-Verified Checksums:** `1`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000c1c`, `0x000e70`, `0x000ecc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000f8c`, `0x000ff0`, `0x00105c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x078fb0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06ba26`, `0x07c5a0`, `0x1b4d78`, `0x2a56b2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
