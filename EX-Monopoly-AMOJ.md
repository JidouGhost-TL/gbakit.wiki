# EX Monopoly

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMOJ-r1-a12637951daa55b6.html)**

- **Full Release Title:** EX Monopoly (Japan) (Rev 1)
- **Game Code / Family:** `AMOJ` / `AMO`
- **Release Key:** `AMOJ-r1-a12637951daa55b6`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `252` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001db0`, `0x01363c`, `0x035650` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x035a00`, `0x03a6a0`, `0x03a704`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02179c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03ac12`, `0x06a348`, `0x29a254`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
