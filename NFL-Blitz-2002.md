# NFL Blitz 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABZE-r0-0a4164d428210b93.html)**

- **Full Release Title:** NFL Blitz 2002 (USA)
- **Game Code / Family:** `ABZE` / `ABZ`
- **Release Key:** `ABZE-r0-0a4164d428210b93`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ABZE-r0-0a4164d428210b93-boot.png) ![Live VRAM Tiles](screenshots/ABZE-r0-0a4164d428210b93-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1089` · Compressed Pointer Tables: `35` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `759` non-zero tiles · `16` active palettes · VRAM ROM matches: `3/3` · PRAM ROM matches: `1/1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`253` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `3` `≥200`) · `18` relative `u32` TOCs · `279` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789` @ `0x20b3d8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x064ce8`, `0x079ea6`, `0x0ea4be`, `0x102182`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
