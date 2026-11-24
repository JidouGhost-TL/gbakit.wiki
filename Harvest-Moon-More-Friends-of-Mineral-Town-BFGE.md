# Harvest Moon - More Friends of Mineral Town

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFGE-r0-e754155f92b4809d.html)** · **[Save Format Map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map)**

- **Full Release Title:** Harvest Moon - More Friends of Mineral Town (USA)
- **Game Code / Family:** `BFGE` / `BFG`
- **Release Key:** `BFGE-r0-e754155f92b4809d`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BFGE-r0-e754155f92b4809d-boot.png) ![Loaded](screenshots/BFGE-r0-e754155f92b4809d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harvest Moon - More Friends of Mineral Town Save Map](Harvest-Moon-More-Friends-of-Mineral-Town-BFGE-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harvest-moon-more-friends-of-mineral-town-bfge/harvest-moon-more-friends-of-mineral-town-bfge.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harvest-moon-more-friends-of-mineral-town-bfge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0d839c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d83a4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d8668`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d8524`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d85e8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d83a8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d8418`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x351c88`, `0x651704`, `0x656914`, `0x65d098`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
