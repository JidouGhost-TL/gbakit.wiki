# Mike Tyson Boxing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AM9P-r0-3eb6ab522d41891c.html)** · **[Save Format Map](Mike-Tyson-Boxing-AM9P-Save-map)**

- **Full Release Title:** Mike Tyson Boxing (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AM9P` / `AM9`
- **Release Key:** `AM9P-r0-3eb6ab522d41891c`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AM9P-r0-3eb6ab522d41891c-boot.png) ![Loaded](screenshots/AM9P-r0-3eb6ab522d41891c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mike Tyson Boxing Save Map](Mike-Tyson-Boxing-AM9P-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mike-tyson-boxing-am9p/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0111e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c8182`, `0x15ed2c`, `0x15ed30`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
