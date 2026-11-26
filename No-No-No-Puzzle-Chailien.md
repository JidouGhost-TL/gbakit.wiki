# No No No Puzzle Chailien

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKRJ-r0-d62a437dfdf20029.html)**

- **Full Release Title:** No No No Puzzle Chailien (Japan)
- **Game Code / Family:** `BKRJ` / `BKR`
- **Release Key:** `BKRJ-r0-d62a437dfdf20029`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BKRJ-r0-d62a437dfdf20029-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x084aa706)
- **Button Sequence:** `B, RIGHT, B, RIGHT, B, A, LEFT, A, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002043` · **ROM Table Address:** `0x084aa706`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BKRJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BKRJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BKRJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `679` · RLE (`0x30`): `0` · Compressed Pointer Tables: `34` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,883,267 B (1.80 MiB) (22.45%) | 1,705 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,860 B (10.6 KiB) (0.13%) | 1 |
| **Unknown** | 6,494,481 B (6.19 MiB) (77.42%) | 1,431 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,137 |
| **Coverage %** | **22.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,762 / 3,137 (56.17%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (691 · 1,711,451 B (1.63 MiB)) · `gfx.gba-palette` (1,010 · 102,880 B (100.5 KiB)) · `rom.multiboot` (1 · 61,524 B (60.1 KiB)) · `audio.m4a-song-table` (1 · 6,544 B (6.4 KiB)) · `compress.bios-huffman` (1 · 676 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00319574` | 471,040 B (460.0 KiB) | `6.662` bits/B | 0 |
| `0x00219D20` | 469,804 B (458.8 KiB) | `6.477` bits/B | 0 |
| `0x0010BA28` | 412,384 B (402.7 KiB) | `5.853` bits/B | 0 |
| `0x002C315C` | 353,272 B (345.0 KiB) | `5.920` bits/B | 0 |
| `0x0076DF48` | 307,384 B (300.2 KiB) | `0.272` bits/B | 0 |

- **Download Asset Map:** [`BKRJ-r0-d62a437dfdf20029.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKRJ-r0-d62a437dfdf20029.asset-map.json.gz) (183,482 B (179.2 KiB))

```sh
gzip -dk BKRJ-r0-d62a437dfdf20029.asset-map.json.gz && gbakit map verify rom.gba BKRJ-r0-d62a437dfdf20029.asset-map.json
gbakit assets export rom.gba --asset-map BKRJ-r0-d62a437dfdf20029.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`13` ASCII strings · `6` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `81` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `173` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1024)**
- **Wireless Adapter (RFU_V1024):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1024` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0008e8`, `0x0089cc`, `0x01d850` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x047644`, `0x0476a8`, `0x047718`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x451c28`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x7db810`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x7f85b0`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x451c34`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7c9004`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x7db81c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x451c40`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7db828`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x7f85c8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b0472`, `0x0f4d58`, `0x2208ba`, `0x264a2c` · SDK signatures: `MBOOT` at `0x451c38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
