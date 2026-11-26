# Pixeline i Pixieland

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQ9Q-r0-24d55fbb19b93ed8.html)** · **[Save Format Map](Pixeline-i-Pixieland-Save-map)**

- **Full Release Title:** Pixeline i Pixieland (Denmark)
- **Game Code / Family:** `BQ9Q` / `BQ9`
- **Release Key:** `BQ9Q-r0-24d55fbb19b93ed8`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQ9Q-r0-24d55fbb19b93ed8-boot.png) ![Loaded](screenshots/BQ9Q-r0-24d55fbb19b93ed8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pixeline i Pixieland Save Map](Pixeline-i-Pixieland-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pixeline-i-pixieland/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,325,935 B (6.03 MiB) (75.41%) | 593 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 369,515 B (360.9 KiB) (4.40%) | 1 |
| **Unknown** | 1,693,158 B (1.61 MiB) (20.18%) | 592 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,186 |
| **Coverage %** | **79.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 606 / 1,186 (51.10%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (214 · 6,268,047 B (5.98 MiB)) · `gfx.gba-palette` (378 · 57,696 B (56.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0003CE4C` | 78,772 B (76.9 KiB) | `6.142` bits/B | 0 |
| `0x00070710` | 77,860 B (76.0 KiB) | `3.131` bits/B | 0 |
| `0x000A091C` | 76,280 B (74.5 KiB) | `4.453` bits/B | 0 |
| `0x00006B94` | 72,724 B (71.0 KiB) | `6.713` bits/B | 0 |
| `0x00186FA4` | 63,780 B (62.3 KiB) | `3.803` bits/B | 0 |

- **Download Asset Map:** [`BQ9Q-r0-24d55fbb19b93ed8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BQ9Q-r0-24d55fbb19b93ed8.asset-map.json.gz) (71,610 B (69.9 KiB))

```sh
gzip -dk BQ9Q-r0-24d55fbb19b93ed8.asset-map.json.gz && gbakit map verify rom.gba BQ9Q-r0-24d55fbb19b93ed8.asset-map.json
gbakit assets export rom.gba --asset-map BQ9Q-r0-24d55fbb19b93ed8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `4` relative `u32` TOCs · `563` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
