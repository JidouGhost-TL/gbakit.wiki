# Rockman EXE 4 - Tournament Red Sun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4WJ-r0-10f8f233f2748c4e.html)**

- **Full Release Title:** Rockman EXE 4 - Tournament Red Sun (Japan)
- **Game Code / Family:** `B4WJ` / `B4W`
- **Release Key:** `B4WJ-r0-10f8f233f2748c4e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `15` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `4` `≥200`) · `21` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x110a6c`, `0x110b2c`, `0x110cb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x110b38`, `0x11114c`, `0x111240`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0b17f8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x5d8fc8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1b1aca`, `0x1be43e`, `0x1c2cb2`, `0x1c4ee8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
