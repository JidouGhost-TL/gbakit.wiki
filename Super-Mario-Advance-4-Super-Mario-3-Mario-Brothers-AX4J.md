# Super Mario Advance 4 - Super Mario 3 + Mario Brothers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AX4J-r1-51b46dd0883ccb74.html)**

- **Full Release Title:** Super Mario Advance 4 - Super Mario 3 + Mario Brothers (Japan) (Rev 1)
- **Game Code / Family:** `AX4J` / `AX4`
- **Release Key:** `AX4J-r1-51b46dd0883ccb74`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 1M`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `6` `≥200`) · `7` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**, **e-Reader Link**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0a8848` · official 18 KB GBP logo @ `0x15eb7c`
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0a8638`, `0x0a88ac`, `0x0a8930` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0a8820`, `0x0a88a8`, `0x0a892c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e6c6e`, `0x1538f4`, `0x2ea9ee`, `0x3335f2` · ARM SWI 0x25 (`0xEF000025`): `0x3b0558`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
