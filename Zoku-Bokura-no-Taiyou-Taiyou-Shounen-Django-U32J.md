# Zoku Bokura no Taiyou - Taiyou Shounen Django

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/U32J-r1-65856f9d2eff795a.html)**

- **Full Release Title:** Zoku Bokura no Taiyou - Taiyou Shounen Django (Japan) (Rev 1)
- **Game Code / Family:** `U32J` / `U32`
- **Release Key:** `U32J-r1-65856f9d2eff795a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/U32J-r1-65856f9d2eff795a-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `U32E` (`U32E-r0-b51b6c667f4ff78f`, header family `U32`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 94,496 B (92.3 KiB) (0.56%) | 1,109 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,557,076 B (2.44 MiB) (15.24%) | 1 |
| **Unknown** | 14,125,644 B (13.47 MiB) (84.20%) | 976 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,086 |
| **Coverage %** | **15.80%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,278 / 2,086 (61.27%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,107 · 86,304 B (84.3 KiB)) · `audio.m4a-song-table` (1 · 8,000 B (7.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00320A78` | 1,074,684 B (1.02 MiB) | `7.033` bits/B | 0 |
| `0x008C0020` | 794,336 B (775.7 KiB) | `6.225` bits/B | 0 |
| `0x00427094` | 757,760 B (740.0 KiB) | `6.651` bits/B | 0 |
| `0x004FDB60` | 679,336 B (663.4 KiB) | `7.239` bits/B | 0 |
| `0x00CDCD00` | 651,004 B (635.7 KiB) | `6.632` bits/B | 0 |

- **Download Asset Map:** [`U32E-r0-b51b6c667f4ff78f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/U32E-r0-b51b6c667f4ff78f.asset-map.json.gz) (125,756 B (122.8 KiB))

```sh
gzip -dk U32E-r0-b51b6c667f4ff78f.asset-map.json.gz && gbakit map verify rom.gba U32E-r0-b51b6c667f4ff78f.asset-map.json
gbakit assets export rom.gba --asset-map U32E-r0-b51b6c667f4ff78f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,874` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `74` ROM pointer tables (`≥32` entries, `0` `≥200`) · `33` relative `u32` TOCs · `276` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0xce4441`
- **Password UI Strings:** `password`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x5a8b70`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x237b00`, `0x237bd0`, `0x237c2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x237ccc`, `0x238718`, `0x248294`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7b0dec`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x23d274`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x5a8b00`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x5a8b0c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x5a8b18`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x262500`, `0x29ef2c`, `0x31238c`, `0x326d84` · SDK signatures: `MBOOT` at `0x5a8b10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
