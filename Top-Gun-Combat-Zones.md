# Top Gun - Combat Zones

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2YE-r0-6948b9dedfd4eaf1.html)**

- **Full Release Title:** Top Gun - Combat Zones (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A2YE` / `A2Y`
- **Release Key:** `A2YE-r0-6948b9dedfd4eaf1`
- **Engine / SDK Community:** `comm-042`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A2YE-r0-6948b9dedfd4eaf1-boot.png) ![Live VRAM Tiles](screenshots/A2YE-r0-6948b9dedfd4eaf1-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `223` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH512_V131`, `FLASH1M_V102`, `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `797` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/97` · PRAM ROM matches: `0/0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,667` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `30` · LZ77 `0x11/12`: `63` · Huffman `0x13`: `21` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `4` `≥200`) · `15` relative `u32` TOCs · `383` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_1M`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXZ0123456789` @ `0x8a896`
- **Password UI Strings:** `password`, `contraseña`, `kennwort`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15d9cc`, `0x16e0ac`, `0x1c8670`, `0x1cfe22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
