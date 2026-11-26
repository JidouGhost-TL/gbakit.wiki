# Shin Bokura no Taiyou - Gyakushuu no Sabata

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/U33J-r0-0b170fc99def2ca5.html)**

- **Full Release Title:** Shin Bokura no Taiyou - Gyakushuu no Sabata (Japan)
- **Game Code / Family:** `U33J` / `U33`
- **Release Key:** `U33J-r0-0b170fc99def2ca5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/U33J-r0-0b170fc99def2ca5-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 116,216 B (113.5 KiB) (0.69%) | 1,622 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,539,772 B (1.47 MiB) (9.18%) | 1 |
| **Unknown** | 15,121,228 B (14.42 MiB) (90.13%) | 1,450 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,073 |
| **Coverage %** | **9.87%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,088 / 3,073 (67.95%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,620 · 104,160 B (101.7 KiB)) · `audio.m4a-song-table` (1 · 11,864 B (11.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00DCC318` | 603,988 B (589.8 KiB) | `6.695` bits/B | 0 |
| `0x00344594` | 547,188 B (534.4 KiB) | `7.353` bits/B | 0 |
| `0x003FC164` | 452,220 B (441.6 KiB) | `6.672` bits/B | 0 |
| `0x00D603DC` | 442,140 B (431.8 KiB) | `5.648` bits/B | 0 |
| `0x0046EFDC` | 364,688 B (356.1 KiB) | `7.077` bits/B | 0 |

- **Download Asset Map:** [`U33J-r0-0b170fc99def2ca5.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/U33J-r0-0b170fc99def2ca5.asset-map.json.gz) (177,521 B (173.4 KiB))

```sh
gzip -dk U33J-r0-0b170fc99def2ca5.asset-map.json.gz && gbakit map verify rom.gba U33J-r0-0b170fc99def2ca5.asset-map.json
gbakit assets export rom.gba --asset-map U33J-r0-0b170fc99def2ca5.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`24` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `77` ROM pointer tables (`≥32` entries, `2` `≥200`) · `82` relative `u32` TOCs · `231` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC), ☀️ Solar Sensor
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x602d60`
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x222650`, `0x222720`, `0x22277c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x22281c`, `0x222d94`, `0x24496c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x227db8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x602cf0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x602cfc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x602d08`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x269418`, `0x2a5e44`, `0x3192a4`, `0x3307f4` · SDK signatures: `MBOOT` at `0x602d00`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
