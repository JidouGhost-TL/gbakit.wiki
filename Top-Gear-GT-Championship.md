# Top Gear GT Championship

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATCE-r0-c0e49cf24be5f95c.html)** · **[Save Format Map](Top-Gear-GT-Championship-Save-map)**

- **Full Release Title:** Top Gear GT Championship (USA)
- **Game Code / Family:** `ATCE` / `ATC`
- **Release Key:** `ATCE-r0-c0e49cf24be5f95c`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08369474)
- **Button Sequence:** `A, DOWN, RIGHT, B, SELECT, START, LEFT, UP, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030024C8` · **ROM Table Address:** `0x08369474`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATCE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Top Gear GT Championship Save Map](Top-Gear-GT-Championship-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/top-gear-gt-championship/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `281` · RLE (`0x30`): `70` · Compressed Pointer Tables: `26` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,199,322 B (1.14 MiB) (28.59%) | 1,309 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 123,876 B (121.0 KiB) (2.95%) | 1 |
| **Unknown** | 2,871,106 B (2.74 MiB) (68.45%) | 811 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,121 |
| **Coverage %** | **31.55%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,407 / 2,121 (66.34%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (285 · 879,888 B (859.3 KiB)) · `compress.bios-huffman` (388 · 226,456 B (221.1 KiB)) · `compress.bios-rle` (494 · 77,426 B (75.6 KiB)) · `gfx.gba-palette` (140 · 14,560 B (14.2 KiB)) · `audio.m4a-song-table` (1 · 800 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00155F70` | 696,736 B (680.4 KiB) | `4.963` bits/B | 0 |
| `0x00208F68` | 424,468 B (414.5 KiB) | `4.912` bits/B | 0 |
| `0x00383DD8` | 375,852 B (367.0 KiB) | `6.610` bits/B | 0 |
| `0x0027099C` | 344,660 B (336.6 KiB) | `4.444` bits/B | 0 |
| `0x00108B28` | 299,508 B (292.5 KiB) | `4.911` bits/B | 0 |

- **Download Asset Map:** [`ATCE-r0-c0e49cf24be5f95c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATCE-r0-c0e49cf24be5f95c.asset-map.json.gz) (113,660 B (111.0 KiB))

```sh
gzip -dk ATCE-r0-c0e49cf24be5f95c.asset-map.json.gz && gbakit map verify rom.gba ATCE-r0-c0e49cf24be5f95c.asset-map.json
gbakit assets export rom.gba --asset-map ATCE-r0-c0e49cf24be5f95c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `2` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `55` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0865e0`, `0x08e380`, `0x0bb3d0`, `0x11f4c2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
