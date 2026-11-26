# Zero One

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AF3J-r0-49e5cc2070d70e3a.html)**

- **Full Release Title:** Zero One (Japan)
- **Game Code / Family:** `AF3J` / `AF3`
- **Release Key:** `AF3J-r0-49e5cc2070d70e3a`
- **Engine / SDK Community:** `comm-055`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AF3J-r0-49e5cc2070d70e3a-boot.png) ![Live VRAM Tiles](screenshots/AF3J-r0-49e5cc2070d70e3a-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0830b25e)
- **Button Sequence:** `UP, RIGHT, DOWN, LEFT, A, B, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000C84` · **ROM Table Address:** `0x0830b25e`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AF3J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AF3J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AF3J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `526` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `909` non-zero tiles · `10` active palettes · VRAM ROM matches: `0/99` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 8,106,893 B (7.73 MiB) (48.32%) | 1,929 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,124,432 B (1.07 MiB) (6.70%) | 1 |
| **Unknown** | 7,545,891 B (7.20 MiB) (44.98%) | 1,226 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,156 |
| **Coverage %** | **55.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,074 / 3,156 (65.72%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (541 · 4,606,892 B (4.39 MiB)) · `compress.bios-lz77` (524 · 3,359,817 B (3.20 MiB)) · `gfx.gba-palette` (862 · 137,984 B (134.8 KiB)) · `audio.m4a-song-table` (1 · 2,008 B (2.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00266024` | 454,628 B (444.0 KiB) | `7.020` bits/B | 0 |
| `0x00548050` | 367,672 B (359.1 KiB) | `1.409` bits/B | 0 |
| `0x00151420` | 228,580 B (223.2 KiB) | `6.618` bits/B | 0 |
| `0x00121314` | 195,824 B (191.2 KiB) | `6.511` bits/B | 0 |
| `0x00189124` | 192,312 B (187.8 KiB) | `7.161` bits/B | 0 |

- **Download Asset Map:** [`AF3J-r0-49e5cc2070d70e3a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AF3J-r0-49e5cc2070d70e3a.asset-map.json.gz) (204,013 B (199.2 KiB))

```sh
gzip -dk AF3J-r0-49e5cc2070d70e3a.asset-map.json.gz && gbakit map verify rom.gba AF3J-r0-49e5cc2070d70e3a.asset-map.json
gbakit assets export rom.gba --asset-map AF3J-r0-49e5cc2070d70e3a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`10` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `3` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `5` `≥200`) · `9` relative `u32` TOCs · `182` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0de1a8`, `0x0f4ed4`, `0x19e546`, `0x1e7174`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
