# Kingdom Hearts - Chain of Memories

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8CJ-r0-6d659a3fe3c653ba.html)**

- **Full Release Title:** Kingdom Hearts - Chain of Memories (Japan)
- **Game Code / Family:** `B8CJ` / `B8C`
- **Release Key:** `B8CJ-r0-6d659a3fe3c653ba`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`198` ASCII strings · `34` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `17` `≥200`) · `18` relative `u32` TOCs · `348` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x1217a0`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006df0`, `0x006ec4`, `0x0070cc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006e08`, `0x0074e0`, `0x0075ac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x63b298`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x4311a4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x6d37bc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c00c2`, `0x25b2d8`, `0x25b2ec`, `0x2644f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
