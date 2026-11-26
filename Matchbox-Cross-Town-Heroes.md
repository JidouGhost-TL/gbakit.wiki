# Matchbox Cross Town Heroes

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARQE-r0-21ec9e1cce05932b.html)**

- **Full Release Title:** Matchbox Cross Town Heroes (USA)
- **Game Code / Family:** `ARQE` / `ARQ`
- **Release Key:** `ARQE-r0-21ec9e1cce05932b`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ARQE-r0-21ec9e1cce05932b-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Bonus Emergency Vehicles Unlocked
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Bonus cars unlocked in EWRAM and VRAM update

```sh
gbakit cheat verify ARQE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ARQE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ARQE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 837,644 B (818.0 KiB) (19.97%) | 1,827 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 353,654 B (345.4 KiB) (8.43%) | 1 |
| **Unknown** | 3,003,006 B (2.86 MiB) (71.60%) | 1,714 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,542 |
| **Coverage %** | **28.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,196 / 3,542 (62.00%) | — |

- **Top Identified Formats:** `audio.konami-sample` (100 · 427,020 B (417.0 KiB)) · `gfx.gba-palette` (1,726 · 410,432 B (400.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002983A4` | 113,176 B (110.5 KiB) | `4.355` bits/B | 0 |
| `0x0038A04A` | 102,630 B (100.2 KiB) | `0.947` bits/B | 1 |
| `0x001EAE20` | 87,548 B (85.5 KiB) | `0.568` bits/B | 1 |
| `0x002517B4` | 86,412 B (84.4 KiB) | `0.969` bits/B | 1 |
| `0x002B3FBC` | 86,412 B (84.4 KiB) | `0.406` bits/B | 1 |

- **Download Asset Map:** [`ARQE-r0-21ec9e1cce05932b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ARQE-r0-21ec9e1cce05932b.asset-map.json.gz) (217,749 B (212.6 KiB))

```sh
gzip -dk ARQE-r0-21ec9e1cce05932b.asset-map.json.gz && gbakit map verify rom.gba ARQE-r0-21ec9e1cce05932b.asset-map.json
gbakit assets export rom.gba --asset-map ARQE-r0-21ec9e1cce05932b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`86` ASCII strings · `3` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `3` `≥200`) · `7` relative `u32` TOCs · `408` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x39620`
- **Password UI Strings:** `enter password`, `password`
