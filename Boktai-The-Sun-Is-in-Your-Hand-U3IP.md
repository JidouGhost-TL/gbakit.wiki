# Boktai - The Sun Is in Your Hand

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/U3IP-r0-214285b09200848d.html)**

- **Full Release Title:** Boktai - The Sun Is in Your Hand (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `U3IP` / `U3I`
- **Release Key:** `U3IP-r0-214285b09200848d`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/U3IP-r0-214285b09200848d-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `U3IE` (`U3IE-r0-aad4eaf0b3ab9f80`, header family `U3I`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 93,842 B (91.6 KiB) (0.56%) | 635 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,202,096 B (1.15 MiB) (7.17%) | 1 |
| **Unknown** | 15,481,278 B (14.76 MiB) (92.28%) | 626 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,262 |
| **Coverage %** | **7.72%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 658 / 1,262 (52.14%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (631 · 80,192 B (78.3 KiB)) · `audio.m4a-song-table` (1 · 7,248 B (7.1 KiB)) · `compress.bios-lz77` (2 · 6,210 B (6.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00411030` | 946,156 B (924.0 KiB) | `6.796` bits/B | 0 |
| `0x00E40C10` | 628,652 B (613.9 KiB) | `6.612` bits/B | 0 |
| `0x002F906C` | 555,164 B (542.2 KiB) | `6.774` bits/B | 0 |
| `0x00395588` | 371,972 B (363.3 KiB) | `6.740` bits/B | 0 |
| `0x00250E30` | 368,832 B (360.2 KiB) | `7.388` bits/B | 0 |

- **Download Asset Map:** [`U3IE-r0-aad4eaf0b3ab9f80.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/U3IE-r0-aad4eaf0b3ab9f80.asset-map.json.gz) (83,047 B (81.1 KiB))

```sh
gzip -dk U3IE-r0-aad4eaf0b3ab9f80.asset-map.json.gz && gbakit map verify rom.gba U3IE-r0-aad4eaf0b3ab9f80.asset-map.json
gbakit assets export rom.gba --asset-map U3IE-r0-aad4eaf0b3ab9f80.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,393` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `0` `≥200`) · `42` relative `u32` TOCs · `308` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0xe2be97`
- **Password UI Strings:** `passcode`

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x562c10`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1c7b44`, `0x1c7c14`, `0x1c7c70` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1c7d10`, `0x1c876c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x1cb518`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1eb2a8`, `0x227e34`, `0x2a16f4`, `0x2b60ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
