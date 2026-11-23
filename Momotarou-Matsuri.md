# Momotarou Matsuri

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMMJ-r1-938fa27a934ac3f4.html)** · **[Save Format Map](Momotarou-Matsuri-Save-map)**

- **Full Release Title:** Momotarou Matsuri (Japan) (Rev 1)
- **Game Code / Family:** `AMMJ` / `AMM`
- **Release Key:** `AMMJ-r1-938fa27a934ac3f4`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AMMJ-r1-938fa27a934ac3f4-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Momotarou Matsuri Save Map](Momotarou-Matsuri-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/momotarou-matsuri/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2c4170`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x047136`, `0x17dd3c`, `0x18e124`, `0x19bccc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
