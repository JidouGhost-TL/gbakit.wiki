# Megaman - Battle Network 5 - Team Protoman

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRBE-r0-b35f5890f54784c9.html)**

- **Full Release Title:** Megaman - Battle Network 5 - Team Protoman (USA)
- **Game Code / Family:** `BRBE` / `BRB`
- **Release Key:** `BRBE-r0-b35f5890f54784c9`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BRBE-r0-b35f5890f54784c9-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0813474c)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03003151` · **ROM Table Address:** `0x0813474c`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BRBE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BRBE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BRBE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1182` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 541,503 B (528.8 KiB) (6.46%) | 2,480 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 13,804 B (13.5 KiB) (0.16%) | 1 |
| **Unknown** | 7,833,301 B (7.47 MiB) (93.38%) | 2,254 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,735 |
| **Coverage %** | **6.62%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,556 / 4,735 (53.98%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (322 · 282,219 B (275.6 KiB)) · `gfx.gba-palette` (2,152 · 215,744 B (210.7 KiB)) · `compress.bios-huffman` (4 · 40,372 B (39.4 KiB)) · `audio.m4a-song-table` (1 · 2,976 B (2.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0055BDE8` | 413,100 B (403.4 KiB) | `6.102` bits/B | 0 |
| `0x0079CD4B` | 392,393 B (383.2 KiB) | `6.661` bits/B | 0 |
| `0x005C10DC` | 286,872 B (280.1 KiB) | `6.263` bits/B | 0 |
| `0x00157B14` | 135,316 B (132.1 KiB) | `6.510` bits/B | 0 |
| `0x002B7750` | 113,588 B (110.9 KiB) | `6.602` bits/B | 0 |

- **Download Asset Map:** [`BRBE-r0-b35f5890f54784c9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BRBE-r0-b35f5890f54784c9.asset-map.json.gz) (280,387 B (273.8 KiB))

```sh
gzip -dk BRBE-r0-b35f5890f54784c9.asset-map.json.gz && gbakit map verify rom.gba BRBE-r0-b35f5890f54784c9.asset-map.json
gbakit assets export rom.gba --asset-map BRBE-r0-b35f5890f54784c9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`4` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `2` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `71` ROM pointer tables (`≥32` entries, `9` `≥200`) · `34` relative `u32` TOCs · `218` OAM metasprite hits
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
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x1430c8`, `0x143188`, `0x143324` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x143194`, `0x1437b0`, `0x1438a4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU_V1024` at offset `0x1bc588`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x1bc594`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x1bc5a0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x18531e`, `0x185d6a`, `0x1a422a`, `0x1b6c04` · SDK signatures: `MBOOT` at `0x1bc598`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
