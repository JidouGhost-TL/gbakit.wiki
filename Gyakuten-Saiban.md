# Gyakuten Saiban

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASBJ-r0-f2690a0f5cfc1c1d.html)**

- **Full Release Title:** Gyakuten Saiban (Japan)
- **Game Code / Family:** `ASBJ` / `ASB`
- **Release Key:** `ASBJ-r0-f2690a0f5cfc1c1d`
- **Engine / SDK Community:** `comm-049`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASBJ-r0-f2690a0f5cfc1c1d-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1148` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`16` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `267` OAM metasprite hits

### Verified ROM Offsets & Notes (Capcom · Visual Novel / Adventure)

- **Verified Text Encoding:** 16-bit LE custom script/kanji bytecode (16x16 1bpp/2bpp kanji sheet + inline court/portrait/BGM script opcodes)
- **Script / Code Pointer Table:** `0x11DC10` (257 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06059e`, `0x107298`, `0x1850e0`, `0x1a2780`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
