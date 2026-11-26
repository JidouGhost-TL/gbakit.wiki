# Sennen Kazoku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKAJ-r0-0000c46dc2c00c45.html)**

- **Full Release Title:** Sennen Kazoku (Japan)
- **Game Code / Family:** `BKAJ` / `BKA`
- **Release Key:** `BKAJ-r0-0000c46dc2c00c45`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKAJ-r0-0000c46dc2c00c45-boot.png)

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKAJ` (`BKAJ-r1-219f91b477b908cc`, header family `BKA`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 126,280 B (123.3 KiB) (0.75%) | 3,477 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 16,650,680 B (15.88 MiB) (99.25%) | 3,443 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 6,921 |
| **Coverage %** | **0.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,545 / 6,921 (51.22%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,475 · 125,600 B (122.7 KiB)) · `audio.m4a-song-table` (1 · 488 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008A7044` | 7,704,252 B (7.35 MiB) | `5.309` bits/B | 0 |
| `0x00704FC8` | 1,711,764 B (1.63 MiB) | `5.909` bits/B | 0 |
| `0x00117410` | 1,247,808 B (1.19 MiB) | `5.989` bits/B | 0 |
| `0x004432E4` | 765,436 B (747.5 KiB) | `6.848` bits/B | 0 |
| `0x00508520` | 299,788 B (292.8 KiB) | `6.809` bits/B | 0 |

- **Download Asset Map:** [`BKAJ-r1-219f91b477b908cc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKAJ-r1-219f91b477b908cc.asset-map.json.gz) (344,694 B (336.6 KiB))

```sh
gzip -dk BKAJ-r1-219f91b477b908cc.asset-map.json.gz && gbakit map verify rom.gba BKAJ-r1-219f91b477b908cc.asset-map.json
gbakit assets export rom.gba --asset-map BKAJ-r1-219f91b477b908cc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`43` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `109` ROM pointer tables (`≥32` entries, `31` `≥200`) · `58` relative `u32` TOCs · `278` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x580bf8`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09aec8`, `0x10cc0c`, `0x10cd44` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x10d260`, `0x24a6c8`, `0x24a78c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x580a54`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x580a60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07df20`, `0x257320`, `0x26a5a0`, `0x26bee2` · SDK signatures: `MBOOT` at `0x580a58`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
