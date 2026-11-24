# Kotoba no Puzzle - Mojipittan Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8MJ-r0-8801695772e9102c.html)** · **[Save Format Map](Kotoba-no-Puzzle-Mojipittan-Advance-Save-map)**

- **Full Release Title:** Kotoba no Puzzle - Mojipittan Advance (Japan)
- **Game Code / Family:** `A8MJ` / `A8M`
- **Release Key:** `A8MJ-r0-8801695772e9102c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8MJ-r0-8801695772e9102c-boot.png) ![Loaded](screenshots/A8MJ-r0-8801695772e9102c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kotoba no Puzzle - Mojipittan Advance Save Map](Kotoba-no-Puzzle-Mojipittan-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kotoba-no-puzzle-mojipittan-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `127` · Huffman `0x13`: `42` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `906` ROM pointer tables (`≥32` entries, `282` `≥200`) · `13` relative `u32` TOCs · `293` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x160658`, `0x1d7e90`, `0x1d8b4a`, `0x1d943c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
