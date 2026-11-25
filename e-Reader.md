# e-Reader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PSAE-r0-72bf37f887e896ad.html)**

- **Full Release Title:** e-Reader (USA)
- **Game Code / Family:** `PSAE` / `PSA`
- **Release Key:** `PSAE-r0-72bf37f887e896ad`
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03b610`, `0x03b6bc`, `0x03ba5c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03bb08`, `0x03bbcc`, `0x03bc5c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0394f4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0397d0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0397d4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x039830`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x039764`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x039834`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0394fc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03973c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0560ba`, `0x0acccc`, `0x13a07e`, `0x141a1e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
