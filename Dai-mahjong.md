# Dai-mahjong.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHMJ-r0-b4cf221471d9bbf8.html)**

- **Full Release Title:** Dai-mahjong. (Japan)
- **Game Code / Family:** `AHMJ` / `AHM`
- **Release Key:** `AHMJ-r0-b4cf221471d9bbf8`
- **Engine / SDK Community:** `comm-075`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AHMJ-r0-b4cf221471d9bbf8-boot.png) ![Live VRAM Tiles](screenshots/AHMJ-r0-b4cf221471d9bbf8-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `SRAM_V112`
- **Live mGBA VRAM/PRAM Probe (600f):** `1200` non-zero tiles · `32` active palettes · VRAM ROM matches: `112/112` · PRAM ROM matches: `2/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `5` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `492` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x015928`, `0x0159f8`, `0x015a40` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0158b0`, `0x016908`, `0x016a20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0194ce`, `0x02d93e`, `0x0a71ac`, `0x0e648e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
