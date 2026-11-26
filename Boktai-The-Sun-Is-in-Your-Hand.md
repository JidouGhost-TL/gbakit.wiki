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

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 45,434 B (44.4 KiB) (0.27%) | 338 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 8,325,272 B (7.94 MiB) (49.62%) | 1 |
| **Unknown** | 8,406,510 B (8.02 MiB) (50.11%) | 327 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 666 |
| **Coverage %** | **49.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 355 / 666 (53.30%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (332 · 26,464 B (25.8 KiB)) · `compress.bios-lz77` (3 · 11,190 B (10.9 KiB)) · `audio.m4a-song-table` (1 · 6,776 B (6.6 KiB)) · `compress.bios-huffman` (1 · 812 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00285EA4` | 869,004 B (848.6 KiB) | `7.041` bits/B | 0 |
| `0x00740280` | 848,012 B (828.1 KiB) | `6.518` bits/B | 0 |
| `0x0035A150` | 753,116 B (735.5 KiB) | `7.075` bits/B | 0 |
| `0x00563F20` | 312,668 B (305.3 KiB) | `6.473` bits/B | 0 |
| `0x0023080C` | 310,756 B (303.5 KiB) | `7.329` bits/B | 0 |

- **Download Asset Map:** [`A3IJ-r224-ecfc68885942fab1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3IJ-r224-ecfc68885942fab1.asset-map.json.gz) (43,702 B (42.7 KiB))

```sh
gzip -dk A3IJ-r224-ecfc68885942fab1.asset-map.json.gz && gbakit map verify rom.gba A3IJ-r224-ecfc68885942fab1.asset-map.json
gbakit assets export rom.gba --asset-map A3IJ-r224-ecfc68885942fab1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`877` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `30` ROM pointer tables (`≥32` entries, `0` `≥200`) · `16` relative `u32` TOCs · `203` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x42ee08`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `4` load references in code
- **Solar Sensor Interface:** `photodiode_adc_solar_sensor` on `cartridge_gpio_bit3` (`0x080000C4`, `0x080000C6`, `0x080000C8`)
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x19eba8`, `0x19ec54`, `0x19eca4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x19edc0`, `0x19f6f8`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x1a23b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c1ca8`, `0x1fe834`, `0x2780f4`, `0x28caec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
