# Pocket Monsters - Sapphire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXPJ-r0-812a0edaa5065fe1.html)**

- **Full Release Title:** Pocket Monsters - Sapphire (Japan) (Pokemon Box)
- **Game Code / Family:** `AXPJ` / `AXP`
- **Release Key:** `AXPJ-r0-812a0edaa5065fe1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AXPJ-r0-812a0edaa5065fe1-boot.png)

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`23` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `104` ROM pointer tables (`≥32` entries, `17` `≥200`) · `22` relative `u32` TOCs · `96` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x655028`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004d54`, `0x005544`, `0x005cd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0063a0`, `0x006464`, `0x1ad82c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x16f314`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x6a19e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10d15c`, `0x169b74`, `0x200894`, `0x20f524`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
