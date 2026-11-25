# Card e-Reader+

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PSAJ-r0-db0a82027ac17da6.html)**

- **Full Release Title:** Card e-Reader+ (Japan)
- **Game Code / Family:** `PSAJ` / `PSA`
- **Release Key:** `PSAJ-r0-db0a82027ac17da6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`420` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `12` · RLE `0x14/15`: `38`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `238` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Firmware**
- **e-Reader Firmware:** Official Nintendo e-Reader / Card e-Reader+ optical scanner firmware (`vpk0`)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03ca2c`, `0x03cae8`, `0x03ceb8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03ca38`, `0x03cfc0`, `0x03d094`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x03a600`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x03a87c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03a880`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03a8dc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x03a810`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x03a8e0`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03a608`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03a7e8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06784e`, `0x0bcbb8`, `0x149ed6`, `0x159da6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
