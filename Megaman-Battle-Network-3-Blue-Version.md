# Megaman - Battle Network 3 - Blue Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3XE-r0-8c6767788f99dc9e.html)**

- **Full Release Title:** Megaman - Battle Network 3 - Blue Version (USA)
- **Game Code / Family:** `A3XE` / `A3X`
- **Release Key:** `A3XE-r0-8c6767788f99dc9e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0803c35c)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002240` · **ROM Table Address:** `0x0803c35c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A3XE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A3XE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A3XE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 240,428 B (234.8 KiB) (2.87%) | 2,423 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,084 B (1.1 KiB) (0.01%) | 1 |
| **Unknown** | 8,147,096 B (7.77 MiB) (97.12%) | 2,005 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,429 |
| **Coverage %** | **2.88%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,648 / 4,429 (59.79%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,418 · 175,296 B (171.2 KiB)) · `compress.bios-rle` (1 · 47,490 B (46.4 KiB)) · `compress.bios-lz77` (1 · 8,414 B (8.2 KiB)) · `compress.bios-huffman` (1 · 6,396 B (6.2 KiB)) · `audio.m4a-song-table` (1 · 2,640 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00702E6C` | 1,035,608 B (1011.3 KiB) | `6.597` bits/B | 1 |
| `0x001C5DB0` | 211,800 B (206.8 KiB) | `7.282` bits/B | 0 |
| `0x001744F8` | 142,832 B (139.5 KiB) | `7.266` bits/B | 0 |
| `0x00290AD0` | 117,412 B (114.7 KiB) | `7.065` bits/B | 0 |
| `0x00240428` | 113,008 B (110.4 KiB) | `5.313` bits/B | 0 |

- **Download Asset Map:** [`A3XE-r0-8c6767788f99dc9e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A3XE-r0-8c6767788f99dc9e.asset-map.json.gz) (242,873 B (237.2 KiB))

```sh
gzip -dk A3XE-r0-8c6767788f99dc9e.asset-map.json.gz && gbakit map verify rom.gba A3XE-r0-8c6767788f99dc9e.asset-map.json
gbakit assets export rom.gba --asset-map A3XE-r0-8c6767788f99dc9e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`9` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `52` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `96` ROM pointer tables (`≥32` entries, `9` `≥200`) · `8` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Verified Deep Dive (Capcom):** `obfuscated_8digit_lotto_table`
- **Verified Format:** 8-char
- **Verified Alphabet:** `0123456789 (8-digit decimal)`
- **Verified ROM Offsets:** Pow10 Table: A3XE `0x0042cc` · BR5E `0x040d6c`
- **Storage Note:** 8-digit Lotto codes do not appear as plaintext ASCII, raw 0..9, single-byte XOR, or uncompressed u32/BCD tables in USA ROMs; Capcom packs/obfuscates Number Trader reward tables inside event/compressed structures.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003550`, `0x011c40`, `0x03e880` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23729c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02def4`, `0x02df14`, `0x19b198`, `0x19f17c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
