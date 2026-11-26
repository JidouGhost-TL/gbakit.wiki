# bit Generations - Coloris

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVAJ-r0-c19ad6c97f3a43c2.html)**

- **Full Release Title:** bit Generations - Coloris (Japan) (En)
- **Game Code / Family:** `BVAJ` / `BVA`
- **Release Key:** `BVAJ-r0-c19ad6c97f3a43c2`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BVAJ-r0-c19ad6c97f3a43c2-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 90,881 B (88.8 KiB) (0.54%) | 287 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,514,060 B (2.40 MiB) (14.98%) | 1 |
| **Unknown** | 14,172,275 B (13.52 MiB) (84.47%) | 206 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 494 |
| **Coverage %** | **15.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 301 / 494 (60.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (284 · 64,288 B (62.8 KiB)) · `studio.is-asc03` (1 · 25,217 B (24.6 KiB)) · `audio.m4a-song-table` (1 · 1,184 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00386340` | 3,203,024 B (3.05 MiB) | `7.564` bits/B | 1 |
| `0x008F08B4` | 2,404,376 B (2.29 MiB) | `7.494` bits/B | 0 |
| `0x00B908D4` | 2,126,060 B (2.03 MiB) | `7.185` bits/B | 0 |
| `0x0077FA40` | 1,510,996 B (1.44 MiB) | `5.864` bits/B | 0 |
| `0x00694330` | 964,080 B (941.5 KiB) | `6.152` bits/B | 0 |

- **Download Asset Map:** [`BVAJ-r0-c19ad6c97f3a43c2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BVAJ-r0-c19ad6c97f3a43c2.asset-map.json.gz) (32,526 B (31.8 KiB))

```sh
gzip -dk BVAJ-r0-c19ad6c97f3a43c2.asset-map.json.gz && gbakit map verify rom.gba BVAJ-r0-c19ad6c97f3a43c2.asset-map.json
gbakit assets export rom.gba --asset-map BVAJ-r0-c19ad6c97f3a43c2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`25` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**, **Wireless Adapter (RFU_V1026)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x02f3ce`
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0203f0`, `0x0212c4`, `0x0212f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0203e4`, `0x0204a8`, `0x023f2c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x008038`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0xd979ec`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0xd979f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · SDK signatures: `MBOOT` at `0xd979f0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
