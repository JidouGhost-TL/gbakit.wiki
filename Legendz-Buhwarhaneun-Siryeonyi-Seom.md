# Legendz - Buhwarhaneun Siryeonyi Seom

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLJK-r0-2f3fa0d68c38d5a3.html)**

- **Full Release Title:** Legendz - Buhwarhaneun Siryeonyi Seom (Korea)
- **Game Code / Family:** `BLJK` / `BLJ`
- **Release Key:** `BLJK-r0-2f3fa0d68c38d5a3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BLJK-r0-2f3fa0d68c38d5a3-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`26` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `97` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `4` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `20` `≥200`) · `33` relative `u32` TOCs · `529` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x7d95e4`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Soul Doll Adapter**
- **Soul Doll Adapter:** Bandai Legendz Soul Doll Adapter link-port figurine reader
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bb6d0`, `0x0bb738`, `0x0bb764` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bbad4`, `0x0d2898`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x682dbc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x236894`, `0x3b6ba6`, `0x427c94`, `0x464586`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
