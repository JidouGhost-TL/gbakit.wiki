# World Poker Tour

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B26E-r0-754ec69e3e638569.html)**

- **Full Release Title:** World Poker Tour (USA)
- **Game Code / Family:** `B26E` / `B26`
- **Release Key:** `B26E-r0-754ec69e3e638569`
- **Engine / SDK Community:** `comm-086`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B26E-r0-754ec69e3e638569-boot.png) ![Live VRAM Tiles](screenshots/B26E-r0-754ec69e3e638569-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`
- **Live mGBA VRAM/PRAM Probe (600f):** `772` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/133` · PRAM ROM matches: `1/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,056` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `226` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a0fcc`, `0x2a86d6`, `0x2e48ee`, `0x2ed034`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
