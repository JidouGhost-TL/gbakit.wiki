# Extreme Skate Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BESE-r1-da101d63777c3fcd.html)** · **[Save Format Map](Extreme-Skate-Adventure-Save-map)**

- **Full Release Title:** Extreme Skate Adventure (USA) (Rev 1)
- **Game Code / Family:** `BESE` / `BES`
- **Release Key:** `BESE-r1-da101d63777c3fcd`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Extreme Skate Adventure Save Map](Extreme-Skate-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/extreme-skate-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x01eb48`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2e4df4`, `0x5c5b34`, `0x5c665c`, `0x5c97a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
