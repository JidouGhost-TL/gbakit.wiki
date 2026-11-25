# Revenge of Shinobi, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3RE-r0-f409136893839ced.html)**

- **Full Release Title:** Revenge of Shinobi, The (USA)
- **Game Code / Family:** `A3RE` / `A3R`
- **Release Key:** `A3RE-r0-f409136893839ced`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3RE-r0-f409136893839ced-boot.png) ![Live VRAM Tiles](screenshots/A3RE-r0-f409136893839ced-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `215` · RLE (`0x30`): `12` · Compressed Pointer Tables: `0` · SDK Save Tags: none
- **Live mGBA VRAM/PRAM Probe (600f):** `390` non-zero tiles · `16` active palettes · VRAM ROM matches: `0/49` · PRAM ROM matches: `2/2`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`340` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `11` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `128` ROM pointer tables (`≥32` entries, `13` `≥200`) · `0` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x5daa0`
- **Password UI Strings:** `enter
password`, `enter a password`, `enter password`, `invalid
password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b192e`, `0x0b85d0`, `0x0cf4aa`, `0x0f8c1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
