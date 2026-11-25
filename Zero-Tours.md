# Zero-Tours

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZTJ-r0-4cb55fff4e7daecb.html)**

- **Full Release Title:** Zero-Tours (Japan)
- **Game Code / Family:** `AZTJ` / `AZT`
- **Release Key:** `AZTJ-r0-4cb55fff4e7daecb`
- **Engine / SDK Community:** `comm-078`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AZTJ-r0-4cb55fff4e7daecb-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `733` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `FLASH_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `26` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `12` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `128` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0caea8`, `0x0caf24`, `0x0caf4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0cb254`, `0x0d80c4`, `0x0da1f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x07b1a8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1d268c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f64ee`, `0x215238`, `0x25c878`, `0x289036` · ARM SWI 0x25 (`0xEF000025`): `0x13bf80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
