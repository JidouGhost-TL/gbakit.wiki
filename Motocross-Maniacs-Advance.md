# Motocross Maniacs Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMRE-r0-564dd72f7c6041d9.html)**

- **Full Release Title:** Motocross Maniacs Advance (USA) (En,Es)
- **Game Code / Family:** `AMRE` / `AMR`
- **Release Key:** `AMRE-r0-564dd72f7c6041d9`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AMRE-r0-564dd72f7c6041d9-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Tracks & Secret Riders Unlocked
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000800`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and all tracks/mini-games unlocked in VRAM & IWRAM

```sh
gbakit cheat verify AMRE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AMRE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AMRE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,595,253 B (1.52 MiB) (38.03%) | 1,259 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 555,092 B (542.1 KiB) (13.23%) | 1 |
| **Unknown** | 2,043,959 B (1.95 MiB) (48.73%) | 1,213 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,473 |
| **Coverage %** | **51.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,119 / 2,473 (45.25%) | — |

- **Top Identified Formats:** `audio.konami-sample` (164 · 674,397 B (658.6 KiB)) · `rom.multiboot` (3 · 537,752 B (525.1 KiB)) · `gfx.gba-palette` (1,091 · 382,912 B (373.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00281A94` | 472,296 B (461.2 KiB) | `6.943` bits/B | 1 |
| `0x0004FF18` | 62,216 B (60.8 KiB) | `4.185` bits/B | 0 |
| `0x00027D40` | 42,352 B (41.4 KiB) | `6.594` bits/B | 0 |
| `0x0004522C` | 38,316 B (37.4 KiB) | `4.068` bits/B | 0 |
| `0x00038FF0` | 33,568 B (32.8 KiB) | `4.447` bits/B | 0 |

- **Download Asset Map:** [`AMRE-r0-564dd72f7c6041d9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMRE-r0-564dd72f7c6041d9.asset-map.json.gz) (151,876 B (148.3 KiB))

```sh
gzip -dk AMRE-r0-564dd72f7c6041d9.asset-map.json.gz && gbakit map verify rom.gba AMRE-r0-564dd72f7c6041d9.asset-map.json
gbakit assets export rom.gba --asset-map AMRE-r0-564dd72f7c6041d9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings · `20` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `8` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `70` ROM pointer tables (`≥32` entries, `1` `≥200`) · `21` relative `u32` TOCs · `574` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x029464`, `0x029520`, `0x0296e4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0296dc`, `0x029908`, `0x02996c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02bbaa`, `0x10e4de`, `0x115080`, `0x30394e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
