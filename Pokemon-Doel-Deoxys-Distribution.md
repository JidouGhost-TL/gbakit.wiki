# Pokemon - Doel Deoxys Distribution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUUJ-r0-121e0938a374d57c.html)**

- **Full Release Title:** Pokemon - Doel Deoxys Distribution (Netherlands) (En) (Kiosk)
- **Game Code / Family:** `BUUJ` / `BUU`
- **Release Key:** `BUUJ-r0-121e0938a374d57c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/BUUJ-r0-121e0938a374d57c-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x006208`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00169c`, `0x0016f8`, `0x001ac4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0017b8`, `0x00181c`, `0x001888`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x002106`, `0x00fb08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
