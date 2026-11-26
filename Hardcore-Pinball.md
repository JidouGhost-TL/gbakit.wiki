# Hardcore Pinball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AH6E-r0-6a0c96543627c880.html)** · **[Save Format Map](Hardcore-Pinball-Save-map)**

- **Full Release Title:** Hardcore Pinball (USA, Europe)
- **Game Code / Family:** `AH6E` / `AH6`
- **Release Key:** `AH6E-r0-6a0c96543627c880`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AH6E-r0-6a0c96543627c880-boot.png) ![Loaded](screenshots/AH6E-r0-6a0c96543627c880-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hardcore Pinball Save Map](Hardcore-Pinball-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hardcore-pinball/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 99,439 B (97.1 KiB) (2.37%) | 256 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 915,464 B (894.0 KiB) (21.83%) | 1 |
| **Unknown** | 3,179,401 B (3.03 MiB) (75.80%) | 249 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 506 |
| **Coverage %** | **24.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 256 / 506 (50.59%) | — |

- **Top Identified Formats:** `audio.paragon5-sample` (6 · 58,159 B (56.8 KiB)) · `gfx.gba-palette` (249 · 41,088 B (40.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0029D4D4` | 537,380 B (524.8 KiB) | `5.881` bits/B | 0 |
| `0x0019E59E` | 328,218 B (320.5 KiB) | `6.991` bits/B | 0 |
| `0x0015081C` | 266,476 B (260.2 KiB) | `6.738` bits/B | 0 |
| `0x001F643C` | 245,640 B (239.9 KiB) | `6.054` bits/B | 0 |
| `0x0011D260` | 195,364 B (190.8 KiB) | `6.785` bits/B | 0 |

- **Download Asset Map:** [`AH6E-r0-6a0c96543627c880.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AH6E-r0-6a0c96543627c880.asset-map.json.gz) (28,973 B (28.3 KiB))

```sh
gzip -dk AH6E-r0-6a0c96543627c880.asset-map.json.gz && gbakit map verify rom.gba AH6E-r0-6a0c96543627c880.asset-map.json
gbakit assets export rom.gba --asset-map AH6E-r0-6a0c96543627c880.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`34` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `19` relative `u32` TOCs · `149` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
