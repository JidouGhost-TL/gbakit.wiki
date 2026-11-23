# Legendz - Yomigaeru Shiren no Shima

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BLJJ-r0-553f3849b096a05d.html)**

- **Full Release Title:** Legendz - Yomigaeru Shiren no Shima (Japan)
- **Game Code / Family:** `BLJJ` / `BLJ`
- **Release Key:** `BLJJ-r0-553f3849b096a05d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BLJJ-r0-553f3849b096a05d-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x7efc34`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0bb63c`, `0x0bb6a4`, `0x0bb6d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0bba40`, `0x0d2858`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x69945c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x251b9c`, `0x3d2c06`, `0x47ac3e`, `0x4c6774`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
