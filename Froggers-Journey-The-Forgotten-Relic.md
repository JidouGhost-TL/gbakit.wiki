# Frogger's Journey - The Forgotten Relic

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFJE-r0-3ab7f261854c3506.html)** · **[Save Format Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**

- **Full Release Title:** Frogger's Journey - The Forgotten Relic (USA)
- **Game Code / Family:** `BFJE` / `BFJ`
- **Release Key:** `BFJE-r0-3ab7f261854c3506`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BFJE-r0-3ab7f261854c3506-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Frogger's Journey - The Forgotten Relic Save Map](Froggers-Journey-The-Forgotten-Relic-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/froggers-journey-the-forgotten-relic/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x250ec8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2602a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1d4568`, `0x1db404`, `0x1dbdc4`, `0x1f73ce`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
