# Boktai - The Sun Is in Your Hand

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3IJ-r224-ecfc68885942fab1.html)**

- **Full Release Title:** Boktai - The Sun Is in Your Hand (USA) (Sample)
- **Game Code / Family:** `A3IJ` / `A3I`
- **Release Key:** `A3IJ-r224-ecfc68885942fab1`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A3IJ-r224-ecfc68885942fab1-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `121` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x42ee08`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)
