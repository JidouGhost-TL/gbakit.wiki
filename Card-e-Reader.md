# Card e-Reader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PEAJ-r0-4755881082d2b6af.html)**

- **Full Release Title:** Card e-Reader (Japan)
- **Game Code / Family:** `PEAJ` / `PEA`
- **Release Key:** `PEAJ-r0-4755881082d2b6af`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`9` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `13` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `252` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Firmware**
- **e-Reader Firmware:** Official Nintendo e-Reader / Card e-Reader+ optical scanner firmware (`vpk0`)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04de22`, `0x0a318c`, `0x1304aa`, `0x14037a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
