# Boktai 2 - Solar Boy Django

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/U32P-r0-8a8cc80b597fa30f.html)**

- **Full Release Title:** Boktai 2 - Solar Boy Django (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `U32P` / `U32`
- **Release Key:** `U32P-r0-8a8cc80b597fa30f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/U32P-r0-8a8cc80b597fa30f-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x5a9248`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x23dab4`, `0x23db84`, `0x23dbe0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23dc80`, `0x23e6cc`, `0x24e30c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7a5144`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x243228`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x5a91d8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x5a91e4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x5a91f0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2686ec`, `0x2a5118`, `0x318578`, `0x32cf70` · SDK signatures: `MBOOT` at `0x5a91e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
