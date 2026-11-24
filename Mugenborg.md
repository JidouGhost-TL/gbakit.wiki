# Mugenborg

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AG6J-r0-d42a0dab0d2590b0.html)** · **[Save Format Map](Mugenborg-Save-map)**

- **Full Release Title:** Mugenborg (Japan)
- **Game Code / Family:** `AG6J` / `AG6`
- **Release Key:** `AG6J-r0-d42a0dab0d2590b0`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AG6J-r0-d42a0dab0d2590b0-boot.png) ![Loaded](screenshots/AG6J-r0-d42a0dab0d2590b0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mugenborg Save Map](Mugenborg-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mugenborg/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `9` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `121` ROM pointer tables (`≥32` entries, `11` `≥200`) · `1` relative `u32` TOCs · `139` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x004b00`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x011778`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x162324`, `0x1c3e1c`, `0x1ccfb4`, `0x257540`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
