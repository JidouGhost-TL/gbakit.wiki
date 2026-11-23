# Dragon Ball Z - Collectible Card Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADZE-r0-4cd9ad352ead5b83.html)** · **[Save Format Map](Dragon-Ball-Z-Collectible-Card-Game-Save-map)**

- **Full Release Title:** Dragon Ball Z - Collectible Card Game (USA)
- **Game Code / Family:** `ADZE` / `ADZ`
- **Release Key:** `ADZE-r0-4cd9ad352ead5b83`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ADZE-r0-4cd9ad352ead5b83-boot.png) ![Loaded](screenshots/ADZE-r0-4cd9ad352ead5b83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Collectible Card Game Save Map](Dragon-Ball-Z-Collectible-Card-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-collectible-card-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x05851c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0778b8`, `0x08f7c2`, `0x0ad0a2`, `0x0fc080`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
