# Pinball Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APZP-r0-db2bfae97c982583.html)**

- **Full Release Title:** Pinball Advance (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `APZP` / `APZ`
- **Release Key:** `APZP-r0-db2bfae97c982583`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/APZP-r0-db2bfae97c982583-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x087d92b4)
- **Button Sequence:** `LEFT, A, DOWN, A, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030002D1` · **ROM Table Address:** `0x087d92b4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APZP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/APZP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/APZP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 196,448 B (191.8 KiB) (2.34%) | 1,559 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 71,776 B (70.1 KiB) (0.86%) | 1 |
| **Unknown** | 8,120,384 B (7.74 MiB) (96.80%) | 1,389 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,949 |
| **Coverage %** | **3.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,587 / 2,949 (53.81%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,523 · 195,136 B (190.6 KiB)) · `audio.konami-sample` (35 · 1,120 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00408938` | 3,975,928 B (3.79 MiB) | `6.858` bits/B | 0 |
| `0x00353028` | 725,000 B (708.0 KiB) | `6.869` bits/B | 0 |
| `0x00303B00` | 324,872 B (317.3 KiB) | `6.715` bits/B | 0 |
| `0x001A0610` | 134,148 B (131.0 KiB) | `4.084` bits/B | 0 |
| `0x001E1528` | 124,880 B (122.0 KiB) | `5.074` bits/B | 0 |

- **Download Asset Map:** [`APZP-r0-db2bfae97c982583.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APZP-r0-db2bfae97c982583.asset-map.json.gz) (151,468 B (147.9 KiB))

```sh
gzip -dk APZP-r0-db2bfae97c982583.asset-map.json.gz && gbakit map verify rom.gba APZP-r0-db2bfae97c982583.asset-map.json
gbakit assets export rom.gba --asset-map APZP-r0-db2bfae97c982583.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`56` ASCII strings · `16` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `5` `≥200`) · `16` relative `u32` TOCs · `246` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2f6a8c`, `0x352b6a`, `0x42e330`, `0x455f5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
