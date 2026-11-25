# Yu-Gi-Oh! Duel Monsters 5 Expert 1

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AY5J-r0-59f3141578ae1747.html)**

- **Full Release Title:** Yu-Gi-Oh! Duel Monsters 5 Expert 1 (Japan)
- **Game Code / Family:** `AY5J` / `AY5`
- **Release Key:** `AY5J-r0-59f3141578ae1747`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,497` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `24` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `8` · RLE `0x14/15`: `34`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `2` `≥200`) · `61` relative `u32` TOCs · `249` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00e0c0`, `0x00e134`, `0x016298` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06a748`, `0x07b0b8`, `0x07b0e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2764de`, `0x29b3b2`, `0x2aa12c`, `0x2bd21e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
