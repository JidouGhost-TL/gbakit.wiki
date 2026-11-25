# Slime Morimori Dragon Quest - Shougeki no Shippo Dan

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9KJ-r0-a4f8d475eb877bc3.html)**

- **Full Release Title:** Slime Morimori Dragon Quest - Shougeki no Shippo Dan (Japan)
- **Game Code / Family:** `A9KJ` / `A9K`
- **Release Key:** `A9KJ-r0-a4f8d475eb877bc3`
- **Engine / SDK Community:** `comm-065`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A9KJ-r0-a4f8d475eb877bc3-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `2` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`23` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `9` `≥200`) · `22` relative `u32` TOCs · `573` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0dc830`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18f004`, `0x190578`, `0x1afba8`, `0x568168`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
