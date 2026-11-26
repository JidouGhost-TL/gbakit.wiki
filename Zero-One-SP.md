# Zero One SP

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZOJ-r0-662c5efba869d9d3.html)**

- **Full Release Title:** Zero One SP (Japan)
- **Game Code / Family:** `BZOJ` / `BZO`
- **Release Key:** `BZOJ-r0-662c5efba869d9d3`
- **Engine / SDK Community:** `comm-055`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZOJ-r0-662c5efba869d9d3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x083b02a6)
- **Button Sequence:** `UP, RIGHT, DOWN, LEFT, A, B, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x083b02a6`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZOJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BZOJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BZOJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `886` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 15,671,784 B (14.95 MiB) (93.41%) | 473 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,105,432 B (1.05 MiB) (6.59%) | 468 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 941 |
| **Coverage %** | **93.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 497 / 941 (52.82%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 15,629,188 B (14.91 MiB)) · `compress.bios-huffman` (1 · 22,268 B (21.7 KiB)) · `gfx.gba-palette` (469 · 17,888 B (17.5 KiB)) · `audio.m4a-song-table` (1 · 2,248 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00096C20` | 39,136 B (38.2 KiB) | `6.141` bits/B | 0 |
| `0x000FC638` | 32,968 B (32.2 KiB) | `1.632` bits/B | 0 |
| `0x000760D8` | 32,668 B (31.9 KiB) | `6.173` bits/B | 0 |
| `0x00086ACC` | 31,512 B (30.8 KiB) | `6.126` bits/B | 1 |
| `0x00058304` | 24,228 B (23.7 KiB) | `6.144` bits/B | 0 |

- **Download Asset Map:** [`BZOJ-r0-662c5efba869d9d3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZOJ-r0-662c5efba869d9d3.asset-map.json.gz) (53,375 B (52.1 KiB))

```sh
gzip -dk BZOJ-r0-662c5efba869d9d3.asset-map.json.gz && gbakit map verify rom.gba BZOJ-r0-662c5efba869d9d3.asset-map.json
gbakit assets export rom.gba --asset-map BZOJ-r0-662c5efba869d9d3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `5` `≥200`) · `9` relative `u32` TOCs · `169` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x120c64`, `0x202926`, `0x250174`, `0x25194e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
