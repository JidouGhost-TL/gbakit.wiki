# Advance Wars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWRE-r0-72f5ad9283aa709e.html)**

- **Full Release Title:** Advance Wars (USA)
- **Game Code / Family:** `AWRE` / `AWR`
- **Release Key:** `AWRE-r0-72f5ad9283aa709e`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `688` · RLE (`0x30`): `25` · Compressed Pointer Tables: `25` · SDK Save Tags: `FLASH_V121`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,305` ASCII strings · `29` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `40` · Huffman `0x13`: `8` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `5` `≥200`) · `0` relative `u32` TOCs · `238` OAM metasprite hits

### Verified ROM Offsets & Notes (Intelligent Systems / Nintendo · Turn-Based Strategy)

- **Verified Text Encoding:** Plain ASCII null-terminated strings (with 0x0D=NL, 0x0F=end) + residual Shift-JIS Japanese bank
- **String Pointer Table Entry:** `0x27D434`
- **Sample String Offset:** `0x28072C`
- **Asset Pointer Table:** `0x3AE4EC` (3,079 entries)
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02fe64`, `0x02ff18`, `0x02ff74` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0301c8`, `0x069bfc`, `0x069c60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079682`, `0x0d5438`, `0x1dc11e`, `0x1e2f2a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
