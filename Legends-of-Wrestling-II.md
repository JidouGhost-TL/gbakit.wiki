# Legends of Wrestling II

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2LE-r0-07ebf45c939725cb.html)** · **[Save Format Map](Legends-of-Wrestling-II-Save-map)**

- **Full Release Title:** Legends of Wrestling II (USA, Europe)
- **Game Code / Family:** `A2LE` / `A2L`
- **Release Key:** `A2LE-r0-07ebf45c939725cb`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2LE-r0-07ebf45c939725cb-boot.png) ![Loaded](screenshots/A2LE-r0-07ebf45c939725cb-loaded.png) ![Live VRAM Tiles](screenshots/A2LE-r0-07ebf45c939725cb-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legends of Wrestling II Save Map](Legends-of-Wrestling-II-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legends-of-wrestling-ii/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `225` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `683` non-zero tiles · `32` active palettes · VRAM ROM matches: `0/83` · PRAM ROM matches: `1/3`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5f61dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x164632`, `0x37bde8`, `0x557dd0`, `0x5673b0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
