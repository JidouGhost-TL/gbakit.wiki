# Summon Night - Swordcraft Story 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSKE-r0-e267f052a3f13853.html)**

- **Full Release Title:** Summon Night - Swordcraft Story 2 (USA)
- **Game Code / Family:** `BSKE` / `BSK`
- **Release Key:** `BSKE-r0-e267f052a3f13853`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BSKE-r0-e267f052a3f13853-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2578` · RLE (`0x30`): `212` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`16` ASCII strings · `12` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `1` `≥200`) · `27` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x4fcecc`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007d78`, `0x007e24`, `0x007f5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008060`, `0xbe79a4`, `0xd5b468`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b661a`, `0x0c870c`, `0x0cc20e`, `0x1b5fc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
