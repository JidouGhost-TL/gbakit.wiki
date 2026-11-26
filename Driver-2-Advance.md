# Driver 2 Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADUE-r0-016a292a2d2faf4d.html)** · **[Save Format Map](Driver-2-Advance-Save-map)**

- **Full Release Title:** Driver 2 Advance (USA)
- **Game Code / Family:** `ADUE` / `ADU`
- **Release Key:** `ADUE-r0-016a292a2d2faf4d`
- **Engine / SDK Community:** `comm-036`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ADUE-r0-016a292a2d2faf4d-boot.png) ![Loaded](screenshots/ADUE-r0-016a292a2d2faf4d-loaded.png) ![Live VRAM Tiles](screenshots/ADUE-r0-016a292a2d2faf4d-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driver 2 Advance Save Map](Driver-2-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driver-2-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `41` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `280` non-zero tiles · `2` active palettes · VRAM ROM matches: `35/35` · PRAM ROM matches: `0/0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,294,556 B (1.23 MiB) (15.43%) | 1,372 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 986,876 B (963.7 KiB) (11.76%) | 1 |
| **Unknown** | 6,107,176 B (5.82 MiB) (72.80%) | 1,200 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,573 |
| **Coverage %** | **27.20%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,687 / 2,573 (65.57%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (41 · 1,199,004 B (1.14 MiB)) · `gfx.gba-palette` (1,330 · 95,360 B (93.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00595A38` | 1,142,212 B (1.09 MiB) | `6.963` bits/B | 0 |
| `0x0043202C` | 783,532 B (765.2 KiB) | `0.956` bits/B | 0 |
| `0x00311A14` | 357,176 B (348.8 KiB) | `0.883` bits/B | 0 |
| `0x006BEDF8` | 328,460 B (320.8 KiB) | `5.826` bits/B | 0 |
| `0x003C8DC0` | 230,040 B (224.6 KiB) | `3.289` bits/B | 0 |

- **Download Asset Map:** [`ADUE-r0-016a292a2d2faf4d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADUE-r0-016a292a2d2faf4d.asset-map.json.gz) (160,776 B (157.0 KiB))

```sh
gzip -dk ADUE-r0-016a292a2d2faf4d.asset-map.json.gz && gbakit map verify rom.gba ADUE-r0-016a292a2d2faf4d.asset-map.json
gbakit assets export rom.gba --asset-map ADUE-r0-016a292a2d2faf4d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,239` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `15` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `3` `≥200`) · `32` relative `u32` TOCs · `185` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b952a`, `0x106b0c`, `0x148076`, `0x17056a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
