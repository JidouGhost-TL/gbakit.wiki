# Super Mario Advance 4 - Super Mario Bros. 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AX4E-r1-c8db146071462572.html)**

- **Full Release Title:** Super Mario Advance 4 - Super Mario Bros. 3 (USA) (Rev 1) (Virtual Console)
- **Game Code / Family:** `AX4E` / `AX4`
- **Release Key:** `AX4E-r1-c8db146071462572`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 1M`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `69` ROM pointer tables (`≥32` entries, `6` `≥200`) · `7` relative `u32` TOCs · `156` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**, **e-Reader Link**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x0a8d68` · official 18 KB GBP logo @ `0x15f068`
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0a8b58`, `0x0a8dcc`, `0x0a8e50` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0a8d40`, `0x0a8dc8`, `0x0a8e4c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e75b2`, `0x115d40`, `0x2eb3ea`, `0x333fee` · ARM SWI 0x25 (`0xEF000025`): `0x3b0f54`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
