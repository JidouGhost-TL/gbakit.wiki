# Kirby & The Amazing Mirror

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8KP-r0-f31427d1702f4e3b.html)**

- **Full Release Title:** Kirby & The Amazing Mirror (Europe) (En,Fr,De,Es,It) (Virtual Console)
- **Game Code / Family:** `B8KP` / `B8K`
- **Release Key:** `B8KP-r0-f31427d1702f4e3b`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `46` ROM pointer tables (`≥32` entries, `16` `≥200`) · `6` relative `u32` TOCs · `291` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Rumble (libgbp)**
- **Game Boy Player Rumble (libgbp):** SIO `0x04000120` · ACK `0x8002` @ `0x159500`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01fac8`, `0x030308`, `0x030388` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0309c4`, `0x0316d4`, `0x15816c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125d1c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x125f14`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x159c4a`, `0x16c4d6`, `0x1c0140`, `0x1e1820`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
