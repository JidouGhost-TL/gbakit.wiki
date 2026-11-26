# 2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUFE-r0-6ae7ce9bb46c2624.html)**

- **Full Release Title:** 2 Games in 1! - Dragon Ball Z - Buu's Fury + Dragon Ball GT - Transformation (USA)
- **Game Code / Family:** `BUFE` / `BUF`
- **Release Key:** `BUFE-r0-6ae7ce9bb46c2624`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BUFE-r0-6ae7ce9bb46c2624-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`, `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 327,223 B (319.6 KiB) (1.95%) | 2,316 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 4,676 B (4.6 KiB) (0.03%) | 1 |
| **Unknown** | 16,445,317 B (15.68 MiB) (98.02%) | 2,206 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,523 |
| **Coverage %** | **1.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,363 / 4,523 (52.24%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,313 · 166,176 B (162.3 KiB)) · `compress.bios-rle` (1 · 116,065 B (113.3 KiB)) · `compress.bios-huffman` (1 · 44,790 B (43.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0076B430` | 8,993,164 B (8.58 MiB) | `7.073` bits/B | 0 |
| `0x000C368C` | 546,036 B (533.2 KiB) | `7.836` bits/B | 0 |
| `0x00148BA0` | 412,080 B (402.4 KiB) | `7.836` bits/B | 0 |
| `0x006E8D9C` | 262,128 B (256.0 KiB) | `7.706` bits/B | 0 |
| `0x0030D9F4` | 146,028 B (142.6 KiB) | `6.902` bits/B | 0 |

- **Download Asset Map:** [`BUFE-r0-6ae7ce9bb46c2624.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUFE-r0-6ae7ce9bb46c2624.asset-map.json.gz) (277,857 B (271.3 KiB))

```sh
gzip -dk BUFE-r0-6ae7ce9bb46c2624.asset-map.json.gz && gbakit map verify rom.gba BUFE-r0-6ae7ce9bb46c2624.asset-map.json
gbakit assets export rom.gba --asset-map BUFE-r0-6ae7ce9bb46c2624.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `6` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `14` relative `u32` TOCs · `133` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU-MBOOT)**
- **Wireless Adapter (RFU-MBOOT):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0715ac`, `0x3bfc98`, `0x3c0010` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000740`, `0x06db04`, `0x071594`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7e86c0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07c038`, `0x0e349a`, `0x12e846`, `0x152080` · SDK signatures: `MBOOT` at `0x7e86c4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
