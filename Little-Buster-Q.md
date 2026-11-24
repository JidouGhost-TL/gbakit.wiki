# Little Buster Q

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALQJ-r0-8ac6d541e56a7901.html)**

- **Full Release Title:** Little Buster Q (Japan)
- **Game Code / Family:** `ALQJ` / `ALQ`
- **Release Key:** `ALQJ-r0-8ac6d541e56a7901`
- **Engine / SDK Community:** `comm-078`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ALQJ-r0-8ac6d541e56a7901-boot.png) ![Live VRAM Tiles](screenshots/ALQJ-r0-8ac6d541e56a7901-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1269` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V102`
- **Live mGBA VRAM/PRAM Probe (600f):** `548` non-zero tiles · `3` active palettes · VRAM ROM matches: `0/65` · PRAM ROM matches: `0/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `17` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `5` `≥200`) · `6` relative `u32` TOCs · `166` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0996e4`, `0x099760`, `0x09978c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x099af0`, `0x607b78`, `0x60b7a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08e0b4`, `0x0c62fe`, `0x1affd0`, `0x1e6aaa`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
