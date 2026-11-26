# Megaman - Battle Network 6 - Cybeast Gregar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR5E-r0-572e113eeb53bb29.html)**

- **Full Release Title:** Megaman - Battle Network 6 - Cybeast Gregar (USA)
- **Game Code / Family:** `BR5E` / `BR5`
- **Release Key:** `BR5E-r0-572e113eeb53bb29`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BR5E-r0-572e113eeb53bb29-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1216` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`, `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 625,251 B (610.6 KiB) (7.45%) | 2,743 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 7,316 B (7.1 KiB) (0.09%) | 1 |
| **Unknown** | 7,756,041 B (7.40 MiB) (92.46%) | 2,411 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,155 |
| **Coverage %** | **7.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,855 / 5,155 (55.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (298 · 374,917 B (366.1 KiB)) · `gfx.gba-palette` (2,440 · 232,640 B (227.2 KiB)) · `compress.bios-huffman` (3 · 13,710 B (13.4 KiB)) · `audio.m4a-song-table` (1 · 3,792 B (3.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0078AF72` | 472,058 B (461.0 KiB) | `6.785` bits/B | 0 |
| `0x0016823C` | 367,808 B (359.2 KiB) | `7.466` bits/B | 0 |
| `0x0061A870` | 236,448 B (230.9 KiB) | `5.799` bits/B | 0 |
| `0x00656228` | 187,640 B (183.2 KiB) | `5.893` bits/B | 0 |
| `0x002C7750` | 102,024 B (99.6 KiB) | `6.414` bits/B | 0 |

- **Download Asset Map:** [`BR5E-r0-572e113eeb53bb29.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BR5E-r0-572e113eeb53bb29.asset-map.json.gz) (306,615 B (299.4 KiB))

```sh
gzip -dk BR5E-r0-572e113eeb53bb29.asset-map.json.gz && gbakit map verify rom.gba BR5E-r0-572e113eeb53bb29.asset-map.json
gbakit assets export rom.gba --asset-map BR5E-r0-572e113eeb53bb29.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0x26) (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `72` ROM pointer tables (`≥32` entries, `6` `≥200`) · `30` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Verified Deep Dive (Capcom):** `obfuscated_8digit_lotto_table`
- **Verified Format:** 8-char
- **Verified Alphabet:** `0123456789 (8-digit decimal)`
- **Verified ROM Offsets:** Pow10 Table: A3XE `0x0042cc` · BR5E `0x040d6c`
- **Storage Note:** 8-digit Lotto codes do not appear as plaintext ASCII, raw 0..9, single-byte XOR, or uncompressed u32/BCD tables in USA ROMs; Capcom packs/obfuscates Number Trader reward tables inside event/compressed structures.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**, **Wireless Adapter (RFU_V1024)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x145c90`, `0x145d50`, `0x145eec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x145d5c`, `0x14637c`, `0x14646c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c1f1c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c88a0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1ca414`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c1f28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c88ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1ca420`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c1f34`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c88b8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1ca42c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x15b52a`, `0x15bf76`, `0x17879a`, `0x4fdaec` · SDK signatures: `MBOOT` at `0x1c1f2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
