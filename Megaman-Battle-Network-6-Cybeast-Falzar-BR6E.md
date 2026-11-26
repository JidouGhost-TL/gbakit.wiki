# Megaman - Battle Network 6 - Cybeast Falzar

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR6E-r0-8de4830cb09a55e5.html)**

- **Full Release Title:** Megaman - Battle Network 6 - Cybeast Falzar (USA) (Virtual Console)
- **Game Code / Family:** `BR6E` / `BR6`
- **Release Key:** `BR6E-r0-8de4830cb09a55e5`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BR6E-r0-8de4830cb09a55e5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0813765c)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001153` · **ROM Table Address:** `0x0813765c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BR6E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BR6E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BR6E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1206` · RLE (`0x30`): `0` · Compressed Pointer Tables: `12` · SDK Save Tags: `SRAM_V113`, `SRAM_V113`, `SRAM_V113`, `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BR6E` (`BR6E-r0-a37c1028adb72082`, header family `BR6`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 536,532 B (524.0 KiB) (6.40%) | 2,723 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 7,316 B (7.1 KiB) (0.09%) | 1 |
| **Unknown** | 7,844,760 B (7.48 MiB) (93.52%) | 2,395 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,119 |
| **Coverage %** | **6.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,831 / 5,119 (55.30%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (222 · 282,600 B (276.0 KiB)) · `gfx.gba-palette` (2,497 · 236,864 B (231.3 KiB)) · `compress.bios-huffman` (2 · 13,084 B (12.8 KiB)) · `audio.m4a-song-table` (1 · 3,792 B (3.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00775B60` | 559,116 B (546.0 KiB) | `6.770` bits/B | 1 |
| `0x001707B0` | 326,652 B (319.0 KiB) | `7.409` bits/B | 0 |
| `0x0061E6F4` | 138,764 B (135.5 KiB) | `5.763` bits/B | 0 |
| `0x002C7750` | 102,024 B (99.6 KiB) | `6.414` bits/B | 0 |
| `0x005B86C8` | 85,996 B (84.0 KiB) | `5.709` bits/B | 1 |

- **Download Asset Map:** [`BR6E-r0-a37c1028adb72082.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BR6E-r0-a37c1028adb72082.asset-map.json.gz) (306,163 B (299.0 KiB))

```sh
gzip -dk BR6E-r0-a37c1028adb72082.asset-map.json.gz && gbakit map verify rom.gba BR6E-r0-a37c1028adb72082.asset-map.json
gbakit assets export rom.gba --asset-map BR6E-r0-a37c1028adb72082.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII · custom 1-byte charmap (base 'A' = 0x26) (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `73` ROM pointer tables (`≥32` entries, `6` `≥200`) · `30` relative `u32` TOCs · `220` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**, **Battle Chip Gate**, **Wireless Adapter (RFU_V1024)**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Battle Chip Gate:** Capcom Battle / Progress / Beast Chip Gate link-port toy adapter
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x144140`, `0x144200`, `0x14439c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x14420c`, `0x14482c`, `0x14491c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c03cc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c1f1c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1c88a0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c03d8`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c1f28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1c88ac`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c03e4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c1f34`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1c88b8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1599da`, `0x15a426`, `0x176c4a`, `0x501ab8` · SDK signatures: `MBOOT` at `0x1c03dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
