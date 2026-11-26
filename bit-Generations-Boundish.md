# bit Generations - Boundish

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVDJ-r0-f37ee29693a3c4da.html)**

- **Full Release Title:** bit Generations - Boundish (Japan) (En)
- **Game Code / Family:** `BVDJ` / `BVD`
- **Release Key:** `BVDJ-r0-f37ee29693a3c4da`
- **Engine / SDK Community:** `comm-091`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BVDJ-r0-f37ee29693a3c4da-boot.png) ![Live VRAM Tiles](screenshots/BVDJ-r0-f37ee29693a3c4da-vram.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`
- **Live mGBA VRAM/PRAM Probe (600f):** `676` non-zero tiles · `1` active palettes · VRAM ROM matches: `63/65` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 19,270 B (18.8 KiB) (0.11%) | 117 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 14,604,088 B (13.93 MiB) (87.05%) | 1 |
| **Unknown** | 2,153,858 B (2.05 MiB) (12.84%) | 104 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 222 |
| **Coverage %** | **87.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 102 / 222 (45.95%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (87 · 11,904 B (11.6 KiB)) · `studio.is-asc03` (28 · 6,550 B (6.4 KiB)) · `audio.m4a-song-table` (1 · 624 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001BCD48` | 264,160 B (258.0 KiB) | `3.545` bits/B | 0 |
| `0x0007AE48` | 236,400 B (230.9 KiB) | `5.932` bits/B | 0 |
| `0x000B4AA8` | 228,932 B (223.6 KiB) | `6.419` bits/B | 0 |
| `0x000FA974` | 224,700 B (219.4 KiB) | `6.409` bits/B | 0 |
| `0x000449F4` | 222,052 B (216.8 KiB) | `6.183` bits/B | 1 |

- **Download Asset Map:** [`BVDJ-r0-f37ee29693a3c4da.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BVDJ-r0-f37ee29693a3c4da.asset-map.json.gz) (14,716 B (14.4 KiB))

```sh
gzip -dk BVDJ-r0-f37ee29693a3c4da.asset-map.json.gz && gbakit map verify rom.gba BVDJ-r0-f37ee29693a3c4da.asset-map.json
gbakit assets export rom.gba --asset-map BVDJ-r0-f37ee29693a3c4da.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `4` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `26` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0320c4`, `0x032f98`, `0x032fc4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0320b8`, `0x03217c`, `0x035c00`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0449f8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x071508`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x07d6f0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x071514`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0a9c54`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0ebb20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · SDK signatures: `MBOOT` at `0x0449fc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
