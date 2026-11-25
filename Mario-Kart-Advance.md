# Mario Kart Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMKJ-r0-8c06dc43c6f918a0.html)**

- **Full Release Title:** Mario Kart Advance (Japan) (3DS Virtual Console)
- **Game Code / Family:** `AMKJ` / `AMK`
- **Release Key:** `AMKJ-r0-8c06dc43c6f918a0`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`5` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `8` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `41` ROM pointer tables (`≥32` entries, `0` `≥200`) · `10` relative `u32` TOCs · `121` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00fe50`, `0x0111b0`, `0x011230` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0112ac`, `0x011310`, `0x011380`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x071b86`, `0x0d0862`, `0x1394b4`, `0x173dfc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
