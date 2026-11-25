# Sutakomi - Star Communicator

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASKJ-r0-8431715720d40839.html)**

- **Full Release Title:** Sutakomi - Star Communicator (Japan)
- **Game Code / Family:** `ASKJ` / `ASK`
- **Release Key:** `ASKJ-r0-8431715720d40839`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASKJ-r0-8431715720d40839-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `28` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `475` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0624cc`, `0x062880`, `0x0628d8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x062888`, `0x0649b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x668348`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x668354`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
