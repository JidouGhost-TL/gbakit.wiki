# WarioWare - Twisted!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/RZWE-r0-ee1f05e0dde1ca1c.html)**

- **Full Release Title:** WarioWare - Twisted! (USA, Australia)
- **Game Code / Family:** `RZWE` / `RZW`
- **Release Key:** `RZWE-r0-ee1f05e0dde1ca1c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/RZWE-r0-ee1f05e0dde1ca1c-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** 📳 Rumble Motor, 🎯 Tilt / Gyro Sensor
- **Cartridge Rumble Motor:** `built_in_vibration_motor` actuated by `bit_3 (0x08 on GPIO_PORT_DATA)`
- **Gyro Sensor:** `piezoelectric_angular_rate_gyro_nec_tokin` via `cartridge_gpio_ad7466`
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xd0eb98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19fc58`, `0x208f3e`, `0x21327c`, `0x2228d6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
