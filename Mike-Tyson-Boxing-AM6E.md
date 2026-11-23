# Mike Tyson Boxing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM6E-r0-758f03f068830972.html)** · **[Save Format Map](Mike-Tyson-Boxing-AM6E-Save-map)**

- **Full Release Title:** Mike Tyson Boxing (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AM6E` / `AM6`
- **Release Key:** `AM6E-r0-758f03f068830972`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM6E-r0-758f03f068830972-boot.png) ![Loaded](screenshots/AM6E-r0-758f03f068830972-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mike Tyson Boxing Save Map](Mike-Tyson-Boxing-AM6E-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mike-tyson-boxing-am6e/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0111e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c8182`, `0x15ed2c`, `0x15ed30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
