# Aladdin

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJ6J-r0-8774705c3069564e.html)** · **[Save Format Map](Aladdin-AJ6J-Save-map)**

- **Full Release Title:** Aladdin (Japan)
- **Game Code / Family:** `AJ6J` / `AJ6`
- **Release Key:** `AJ6J-r0-8774705c3069564e`
- **Engine / SDK Community:** `comm-076`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJ6J-r0-8774705c3069564e-boot.png) ![Loaded](screenshots/AJ6J-r0-8774705c3069564e-loaded.png) ![Live VRAM Tiles](screenshots/AJ6J-r0-8774705c3069564e-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aladdin Save Map](Aladdin-AJ6J-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aladdin-aj6j/aladdin-aj6j.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aladdin-aj6j/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `505` non-zero tiles · `15` active palettes · VRAM ROM matches: `2/57` · PRAM ROM matches: `0/3`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0c55f8`, `0x0fc840`, `0x123eea`, `0x182792`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
