# EX Monopoly

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMOJ-r0-f649513b06b42a8d.html)**

- **Full Release Title:** EX Monopoly (Japan)
- **Game Code / Family:** `AMOJ` / `AMO`
- **Release Key:** `AMOJ-r0-f649513b06b42a8d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AMOJ-r0-f649513b06b42a8d-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `46` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V112`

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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002cfc`, `0x02c0c0`, `0x0400cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04047c`, `0x04511c`, `0x045180`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x03a220`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04568e`, `0x0759c0`, `0x2a8cc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
