# Rockman EXE 4.5 - Real Operation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR4J-r0-be703c3821d86305.html)**

- **Full Release Title:** Rockman EXE 4.5 - Real Operation (Japan) (Virtual Console)
- **Game Code / Family:** `BR4J` / `BR4`
- **Release Key:** `BR4J-r0-be703c3821d86305`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BR4J` (`BR4J-r0-588a77da006fb0dc`, header family `BR4`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 814,261 B (795.2 KiB) (9.71%) | 2,783 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 180,732 B (176.5 KiB) (2.15%) | 1 |
| **Unknown** | 7,393,615 B (7.05 MiB) (88.14%) | 2,235 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,019 |
| **Coverage %** | **11.86%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,886 / 5,019 (57.50%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (907 · 609,523 B (595.2 KiB)) · `gfx.gba-palette` (1,873 · 200,096 B (195.4 KiB)) · `audio.m4a-song-table` (1 · 3,992 B (3.9 KiB)) · `compress.bios-huffman` (1 · 458 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001459B8` | 299,400 B (292.4 KiB) | `7.449` bits/B | 0 |
| `0x005B7D4C` | 215,404 B (210.4 KiB) | `5.686` bits/B | 0 |
| `0x002908B8` | 131,316 B (128.2 KiB) | `6.888` bits/B | 0 |
| `0x000F0024` | 128,080 B (125.1 KiB) | `7.037` bits/B | 0 |
| `0x002D6D78` | 104,152 B (101.7 KiB) | `4.239` bits/B | 0 |

- **Download Asset Map:** [`BR4J-r0-588a77da006fb0dc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BR4J-r0-588a77da006fb0dc.asset-map.json.gz) (283,917 B (277.3 KiB))

```sh
gzip -dk BR4J-r0-588a77da006fb0dc.asset-map.json.gz && gbakit map verify rom.gba BR4J-r0-588a77da006fb0dc.asset-map.json
gbakit assets export rom.gba --asset-map BR4J-r0-588a77da006fb0dc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `2` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `15` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `89` ROM pointer tables (`≥32` entries, `4` `≥200`) · `43` relative `u32` TOCs · `248` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Cartridge Hardware & Physical Peripherals

- **Physical Peripherals:** ⏰ Real-Time Clock (RTC)
- **RTC SDK Signature:** `SIIRTC_V001` at offset `0x1d8e00`
- **Cartridge GPIO Register:** `0x080000C4` (`GPIO_PORT_DIRECTION`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C6` (`GPIO_PORT_DATA`) · `4` load references in code
- **Cartridge GPIO Register:** `0x080000C8` (`GPIO_PORT_CONTROL`) · `2` load references in code
- **Hardware Reference Guide:** [Cartridge Hardware & Physical Sensors](Cartridge-Hardware)

## Niche & Rare Accessories

- **Detected Accessories:** **Battle Chip Gate**
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0eb528`, `0x0eb5e8`, `0x0eb774` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0eb5f4`, `0x0ebc0c`, `0x0ebd00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x17ea12`, `0x18856a`, `0x18cef2`, `0x2082cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
