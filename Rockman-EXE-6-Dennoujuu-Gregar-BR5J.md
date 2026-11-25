# Rockman EXE 6 - Dennoujuu Gregar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR5J-r0-9b31d762be54ab6f.html)**

- **Full Release Title:** Rockman EXE 6 - Dennoujuu Gregar (Japan) (Virtual Console)
- **Game Code / Family:** `BR5J` / `BR5`
- **Release Key:** `BR5J-r0-9b31d762be54ab6f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0x26) (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `72` ROM pointer tables (`≥32` entries, `6` `≥200`) · `30` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**, **Wireless Adapter (RFU_V1024)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x150b50`, `0x150c10`, `0x150dac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x150c1c`, `0x151238`, `0x15132c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1ccde0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1d52c8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1ccdec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1d52d4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1ccdf8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1d52e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ade9c`, `0x0ddf18`, `0x1663ee`, `0x166e3a` · SDK signatures: `MBOOT` at `0x1ccdf0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
