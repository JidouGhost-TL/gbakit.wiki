# Minna no Soft Series - Shanghai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSHJ-r0-847856193b87d520.html)** · **[Save Format Map](Minna-no-Soft-Series-Shanghai-Save-map)**

- **Full Release Title:** Minna no Soft Series - Shanghai (Japan)
- **Game Code / Family:** `BSHJ` / `BSH`
- **Release Key:** `BSHJ-r0-847856193b87d520`
- **Engine / SDK Community:** `comm-027`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSHJ-r0-847856193b87d520-boot.png) ![Loaded](screenshots/BSHJ-r0-847856193b87d520-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna no Soft Series - Shanghai Save Map](Minna-no-Soft-Series-Shanghai-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-soft-series-shanghai/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `96` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x17c358`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x17c398`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f0086`, `0x1789d8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
