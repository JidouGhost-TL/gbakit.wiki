# Pokemon - 10th Anniversary Distribution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUUJ-r0-53156ab3f7e0efd7.html)**

- **Full Release Title:** Pokemon - 10th Anniversary Distribution (Germany) (Kiosk)
- **Game Code / Family:** `BUUJ` / `BUU`
- **Release Key:** `BUUJ-r0-53156ab3f7e0efd7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x005fa4`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001cb8`, `0x001d14`, `0x0020e0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001dd4`, `0x001e38`, `0x001ea4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
