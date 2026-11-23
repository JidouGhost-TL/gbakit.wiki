# Advance GTA

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG7J-r0-07bb59b8243c7c86.html)** · **[Save Format Map](Advance-GTA-Save-map)**

- **Full Release Title:** Advance GTA (Japan) (En)
- **Game Code / Family:** `AG7J` / `AG7`
- **Release Key:** `AG7J-r0-07bb59b8243c7c86`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG7J-r0-07bb59b8243c7c86-boot.png) ![Loaded](screenshots/AG7J-r0-07bb59b8243c7c86-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance GTA Save Map](Advance-GTA-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-gta/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `209` · RLE (`0x30`): `2` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V110`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x27d746`, `0x356d36`, `0x361afe`, `0x3dd702`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
