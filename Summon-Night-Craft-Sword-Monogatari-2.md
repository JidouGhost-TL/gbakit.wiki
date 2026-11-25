# Summon Night - Craft Sword Monogatari 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSKJ-r0-9abbff51004531eb.html)**

- **Full Release Title:** Summon Night - Craft Sword Monogatari 2 (Japan)
- **Game Code / Family:** `BSKJ` / `BSK`
- **Release Key:** `BSKJ-r0-9abbff51004531eb`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`16` ASCII strings · `12` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `10` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `1` `≥200`) · `27` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x4a8404`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006a04`, `0x006ab0`, `0x006be8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006cec`, `0xaed1a0`, `0xcde05c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b6e6e`, `0x0c8f60`, `0x0cca62`, `0x1b6814`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
