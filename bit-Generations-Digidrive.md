# bit Generations - Digidrive

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BVHJ-r0-b1038ab5c1fc7f2a.html)**

- **Full Release Title:** bit Generations - Digidrive (Japan) (En)
- **Game Code / Family:** `BVHJ` / `BVH`
- **Release Key:** `BVHJ-r0-b1038ab5c1fc7f2a`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BVHJ-r0-b1038ab5c1fc7f2a-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `114` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 63,753 B (62.3 KiB) (0.38%) | 516 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 3,072 B (3.0 KiB) (0.02%) | 1 |
| **Unknown** | 16,710,391 B (15.94 MiB) (99.60%) | 509 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,026 |
| **Coverage %** | **0.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 532 / 1,026 (51.85%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (478 · 42,656 B (41.7 KiB)) · `compress.bios-lz77` (37 · 20,905 B (20.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00A7E8A4` | 5,642,328 B (5.38 MiB) | `0.028` bits/B | 0 |
| `0x00358654` | 2,577,336 B (2.46 MiB) | `6.587` bits/B | 0 |
| `0x005CDA2C` | 1,775,624 B (1.69 MiB) | `6.254` bits/B | 0 |
| `0x00806820` | 1,174,580 B (1.12 MiB) | `6.782` bits/B | 0 |
| `0x002802C8` | 611,996 B (597.7 KiB) | `6.196` bits/B | 0 |

- **Download Asset Map:** [`BVHJ-r0-b1038ab5c1fc7f2a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BVHJ-r0-b1038ab5c1fc7f2a.asset-map.json.gz) (53,199 B (52.0 KiB))

```sh
gzip -dk BVHJ-r0-b1038ab5c1fc7f2a.asset-map.json.gz && gbakit map verify rom.gba BVHJ-r0-b1038ab5c1fc7f2a.asset-map.json
gbakit assets export rom.gba --asset-map BVHJ-r0-b1038ab5c1fc7f2a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `16` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `3` relative `u32` TOCs · `87` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1026)**
- **Wireless Adapter (RFU_V1026):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1026` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x044390`, `0x045264`, `0x045290` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x044384`, `0x044448`, `0x047ecc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x051c3c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x0847a0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x11265c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x0847ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x112668`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x12277a`, `0x1b8386`, `0x1b8b10`, `0x25cba0` · SDK signatures: `MBOOT` at `0x051c40`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
