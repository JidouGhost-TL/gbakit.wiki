# Pokemon - Sapphire Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AXPE-r0-c36c1b899503e882.html)** · **[Save Format Map](Pokemon-Sapphire-Version-Save-map)**

- **Full Release Title:** Pokemon - Sapphire Version (USA, Europe)
- **Game Code / Family:** `AXPE` / `AXP`
- **Release Key:** `AXPE-r0-c36c1b899503e882`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AXPE-r0-c36c1b899503e882-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pokemon - Sapphire Version Save Map](Pokemon-Sapphire-Version-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pokemon-sapphire-version/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Game Freak Gen 3 custom 1-byte charmap (base 'A' = 0xBB) (`23` ASCII strings · `2` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `0` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `104` ROM pointer tables (`≥32` entries, `17` `≥200`) · `22` relative `u32` TOCs · `96` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x6b091c`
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x007660`, `0x007e68`, `0x0086c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x008d94`, `0x008e58`, `0x1dcd94`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1560e4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x15f52c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0xd24bdc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x22842c`, `0x2370bc`, `0x46e4c2`, `0x4b584c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
