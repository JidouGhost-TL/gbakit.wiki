# Dragon Quest Monsters - Caravan Heart

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9HJ-r0-fb388539b95fdaf6.html)**

- **Full Release Title:** Dragon Quest Monsters - Caravan Heart (Japan)
- **Game Code / Family:** `A9HJ` / `A9H`
- **Release Key:** `A9HJ-r0-fb388539b95fdaf6`
- **Engine / SDK Community:** `comm-065`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A9HJ-r0-fb388539b95fdaf6-boot.png) ![Live VRAM Tiles](screenshots/A9HJ-r0-fb388539b95fdaf6-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `33` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1567` non-zero tiles · `21` active palettes · VRAM ROM matches: `0/191` · PRAM ROM matches: `0/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `5` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `138` ROM pointer tables (`≥32` entries, `37` `≥200`) · `96` relative `u32` TOCs · `513` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x16b150`, `0x189036`, `0x18f368`, `0x21c468`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
