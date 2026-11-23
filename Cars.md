# Cars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCAE-r0-e8fc4f34695f05b2.html)** · **[Save Format Map](Cars-Save-map)**

- **Full Release Title:** Cars (USA, Europe)
- **Game Code / Family:** `BCAE` / `BCA`
- **Release Key:** `BCAE-r0-e8fc4f34695f05b2`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cars Save Map](Cars-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cars/cars.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cars/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `5` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x166920`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14cb54`, `0x519668`, `0x5c0da4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
