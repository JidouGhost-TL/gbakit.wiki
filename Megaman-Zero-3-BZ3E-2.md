# Megaman Zero 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ3E-r0-732289427aaeb644.html)**

- **Full Release Title:** Megaman Zero 3 (USA) (Virtual Console)
- **Game Code / Family:** `BZ3E` / `BZ3`
- **Release Key:** `BZ3E-r0-732289427aaeb644`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`62` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `8` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `67` ROM pointer tables (`≥32` entries, `8` `≥200`) · `11` relative `u32` TOCs · `343` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002500`, `0x0025c0`, `0x00274c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0025cc`, `0x002bf8`, `0x002d00`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7c5160`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1369d4`, `0x156de6`, `0x156e3a`, `0x1c1bf2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
