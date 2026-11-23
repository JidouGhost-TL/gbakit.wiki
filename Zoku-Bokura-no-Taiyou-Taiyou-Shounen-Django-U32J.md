# Zoku Bokura no Taiyou - Taiyou Shounen Django

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/U32J-r1-65856f9d2eff795a.html)**

- **Full Release Title:** Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan) (Rev 1)
- **Game Code / Family:** `U32J` / `U32`
- **Release Key:** `U32J-r1-65856f9d2eff795a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/U32J-r1-65856f9d2eff795a-boot.png)

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x5a8b70`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)
