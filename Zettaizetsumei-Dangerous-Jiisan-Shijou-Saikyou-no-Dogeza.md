# Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZDJ-r0-f90b4cf3c58b0721.html)**

- **Full Release Title:** Zettaizetsumei Dangerous Jiisan - Shijou Saikyou no Dogeza (Japan)
- **Game Code / Family:** `BZDJ` / `BZD`
- **Release Key:** `BZDJ-r0-f90b4cf3c58b0721`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BZDJ-r0-f90b4cf3c58b0721-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x081b7c1c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, UP, UP, DOWN, DOWN, L, R`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03003654` · **ROM Table Address:** `0x081b7c1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZDJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `449` · RLE (`0x30`): `0` · Compressed Pointer Tables: `10` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 420,889 B (411.0 KiB) (5.02%) | 1,469 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,025,284 B (1.93 MiB) (24.14%) | 1 |
| **Unknown** | 5,942,435 B (5.67 MiB) (70.84%) | 1,361 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,831 |
| **Coverage %** | **29.16%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,529 / 2,831 (54.01%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (476 · 279,433 B (272.9 KiB)) · `gfx.gba-palette` (991 · 140,192 B (136.9 KiB)) · `audio.m4a-song-table` (1 · 1,072 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004A5AD0` | 691,168 B (675.0 KiB) | `3.570` bits/B | 0 |
| `0x00060120` | 332,268 B (324.5 KiB) | `6.919` bits/B | 0 |
| `0x000B132C` | 199,596 B (194.9 KiB) | `6.973` bits/B | 0 |
| `0x003F1A8D` | 158,579 B (154.9 KiB) | `3.682` bits/B | 0 |
| `0x000E1EF8` | 134,612 B (131.5 KiB) | `7.705` bits/B | 0 |

- **Download Asset Map:** [`BZDJ-r0-f90b4cf3c58b0721.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZDJ-r0-f90b4cf3c58b0721.asset-map.json.gz) (142,204 B (138.9 KiB))

```sh
gzip -dk BZDJ-r0-f90b4cf3c58b0721.asset-map.json.gz && gbakit map verify rom.gba BZDJ-r0-f90b4cf3c58b0721.asset-map.json
gbakit assets export rom.gba --asset-map BZDJ-r0-f90b4cf3c58b0721.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`29` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `4` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `443` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x079d9e`, `0x0a4772`, `0x0dbfe2`, `0x5851ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
