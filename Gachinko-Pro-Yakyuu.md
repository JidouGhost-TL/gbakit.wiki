# Gachinko Pro Yakyuu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANYJ-r0-a5e996830622f7f5.html)** · **[Save Format Map](Gachinko-Pro-Yakyuu-Save-map)**

- **Full Release Title:** Gachinko Pro Yakyuu (Japan)
- **Game Code / Family:** `ANYJ` / `ANY`
- **Release Key:** `ANYJ-r0-a5e996830622f7f5`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ANYJ-r0-a5e996830622f7f5-boot.png) ![Loaded](screenshots/ANYJ-r0-a5e996830622f7f5-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Gachinko Pro Yakyuu Save Map](Gachinko-Pro-Yakyuu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/gachinko-pro-yakyuu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1cae5c`, `0x33f5da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
