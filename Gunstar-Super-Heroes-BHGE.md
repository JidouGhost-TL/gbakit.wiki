# Gunstar Super Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BHGE-r0-392eff9282764f7e.html)** · **[Save Format Map](Gunstar-Super-Heroes-BHGE-Save-map)**

- **Full Release Title:** Gunstar Super Heroes (USA)
- **Game Code / Family:** `BHGE` / `BHG`
- **Release Key:** `BHGE-r0-392eff9282764f7e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BHGE-r0-392eff9282764f7e-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gunstar Super Heroes Save Map](Gunstar-Super-Heroes-BHGE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gunstar-super-heroes-bhge/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0e8a98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1073c4`, `0x114e5e`, `0x18bb6e`, `0x1d5414`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
