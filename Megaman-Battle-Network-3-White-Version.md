# Megaman - Battle Network 3 - White Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6BE-r0-a161aa80e9ee7e07.html)**

- **Full Release Title:** Megaman - Battle Network 3 - White Version (USA)
- **Game Code / Family:** `A6BE` / `A6B`
- **Release Key:** `A6BE-r0-a161aa80e9ee7e07`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0803c374)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002240` · **ROM Table Address:** `0x0803c374`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A6BE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A6BE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A6BE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 188,142 B (183.7 KiB) (2.24%) | 2,456 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,084 B (1.1 KiB) (0.01%) | 1 |
| **Unknown** | 8,199,382 B (7.82 MiB) (97.74%) | 2,037 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,494 |
| **Coverage %** | **2.26%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,686 / 4,494 (59.77%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,453 · 176,896 B (172.8 KiB)) · `compress.bios-lz77` (1 · 8,414 B (8.2 KiB)) · `audio.m4a-song-table` (1 · 2,640 B (2.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00705B08` | 1,024,188 B (1000.2 KiB) | `6.603` bits/B | 0 |
| `0x001495BC` | 175,644 B (171.5 KiB) | `7.171` bits/B | 8 |
| `0x001C5CB0` | 172,888 B (168.8 KiB) | `7.214` bits/B | 0 |
| `0x0064238C` | 126,312 B (123.4 KiB) | `5.500` bits/B | 0 |
| `0x00290AD0` | 117,412 B (114.7 KiB) | `7.065` bits/B | 0 |

- **Download Asset Map:** [`A6BE-r0-a161aa80e9ee7e07.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6BE-r0-a161aa80e9ee7e07.asset-map.json.gz) (266,416 B (260.2 KiB))

```sh
gzip -dk A6BE-r0-a161aa80e9ee7e07.asset-map.json.gz && gbakit map verify rom.gba A6BE-r0-a161aa80e9ee7e07.asset-map.json
gbakit assets export rom.gba --asset-map A6BE-r0-a161aa80e9ee7e07.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x25) (`9` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `96` ROM pointer tables (`≥32` entries, `9` `≥200`) · `8` relative `u32` TOCs · `178` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003550`, `0x011c40`, `0x03e898` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23729c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x032e34`, `0x19b098`, `0x19f07c`, `0x200764`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
