# Rockman EXE 4.5 - Real Operation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR4J-r0-588a77da006fb0dc.html)**

- **Full Release Title:** Rockman EXE 4.5 - Real Operation (Japan)
- **Game Code / Family:** `BR4J` / `BR4`
- **Release Key:** `BR4J-r0-588a77da006fb0dc`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BR4J-r0-588a77da006fb0dc-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `2` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `15` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `89` ROM pointer tables (`≥32` entries, `4` `≥200`) · `43` relative `u32` TOCs · `248` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x1d8e00`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Battle Chip Gate**
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0eb528`, `0x0eb5e8`, `0x0eb774` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0eb5f4`, `0x0ebc0c`, `0x0ebd00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17ea12`, `0x18856a`, `0x18cef2`, `0x2082cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
