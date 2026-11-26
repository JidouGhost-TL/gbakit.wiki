# Sitafei De Chuanshuo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASTC-r0-3a097b1fdcb6d688.html)** · **[Save Format Map](Sitafei-De-Chuanshuo-Save-map)**

- **Full Release Title:** Sitafei De Chuanshuo (China) (Proto)
- **Game Code / Family:** `ASTC` / `AST`
- **Release Key:** `ASTC-r0-3a097b1fdcb6d688`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ASTC-r0-3a097b1fdcb6d688-boot.png) ![Loaded](screenshots/ASTC-r0-3a097b1fdcb6d688-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sitafei De Chuanshuo Save Map](Sitafei-De-Chuanshuo-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sitafei-de-chuanshuo/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ASTJ` (`ASTJ-r0-b606b80bd68edf8d`, header family `AST`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,375,421 B (1.31 MiB) (16.40%) | 1,902 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,182,416 B (1.13 MiB) (14.10%) | 1 |
| **Unknown** | 5,830,771 B (5.56 MiB) (69.51%) | 1,686 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,589 |
| **Coverage %** | **30.49%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,970 / 3,589 (54.89%) | — |

- **Top Identified Formats:** `compress.bios-rle` (209 · 724,105 B (707.1 KiB)) · `compress.bios-lz77` (609 · 532,036 B (519.6 KiB)) · `gfx.gba-palette` (1,082 · 118,144 B (115.4 KiB)) · `audio.m4a-song-table` (1 · 944 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004F5C1D` | 2,005,267 B (1.91 MiB) | `6.093` bits/B | 0 |
| `0x000880A8` | 294,708 B (287.8 KiB) | `7.482` bits/B | 0 |
| `0x001B0124` | 205,816 B (201.0 KiB) | `6.704` bits/B | 0 |
| `0x001E2B4C` | 162,236 B (158.4 KiB) | `6.877` bits/B | 0 |
| `0x00131B40` | 137,516 B (134.3 KiB) | `6.109` bits/B | 0 |

- **Download Asset Map:** [`ASTJ-r0-b606b80bd68edf8d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ASTJ-r0-b606b80bd68edf8d.asset-map.json.gz) (185,359 B (181.0 KiB))

```sh
gzip -dk ASTJ-r0-b606b80bd68edf8d.asset-map.json.gz && gbakit map verify rom.gba ASTJ-r0-b606b80bd68edf8d.asset-map.json
gbakit assets export rom.gba --asset-map ASTJ-r0-b606b80bd68edf8d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`62` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `6` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `100` ROM pointer tables (`≥32` entries, `6` `≥200`) · `0` relative `u32` TOCs · `290` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x29dc78`, `0x29dc94`, `0x29dcb0`, `0x29dccc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
