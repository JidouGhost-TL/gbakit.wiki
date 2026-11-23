# Hikaru no Go 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKEJ-r0-33f2160de8880d2f.html)** · **[Save Format Map](Hikaru-no-Go-2-Save-map)**

- **Full Release Title:** Hikaru no Go 2 (Japan)
- **Game Code / Family:** `AKEJ` / `AKE`
- **Release Key:** `AKEJ-r0-33f2160de8880d2f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKEJ-r0-33f2160de8880d2f-boot.png) ![Loaded](screenshots/AKEJ-r0-33f2160de8880d2f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hikaru no Go 2 Save Map](Hikaru-no-Go-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hikaru-no-go-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a9158`, `0x2bf6f8`, `0x2c99b8`, `0x2d8c96`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
