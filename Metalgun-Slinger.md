# Metalgun Slinger

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAPJ-r0-13119409b11008bd.html)** · **[Save Format Map](Metalgun-Slinger-Save-map)**

- **Full Release Title:** Metalgun Slinger (Japan)
- **Game Code / Family:** `AAPJ` / `AAP`
- **Release Key:** `AAPJ-r0-13119409b11008bd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAPJ-r0-13119409b11008bd-boot.png) ![Loaded](screenshots/AAPJ-r0-13119409b11008bd-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metalgun Slinger Save Map](Metalgun-Slinger-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metalgun-slinger/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `563` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`, `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,919,877 B (1.83 MiB) (22.89%) | 1,135 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 415,292 B (405.6 KiB) (4.95%) | 1 |
| **Unknown** | 6,053,439 B (5.77 MiB) (72.16%) | 1,020 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,156 |
| **Coverage %** | **27.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,196 / 2,156 (55.47%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (580 · 1,895,645 B (1.81 MiB)) · `gfx.gba-palette` (553 · 23,936 B (23.4 KiB)) · `gba.rom-header` (1 · 192 B) · `audio.m4a-song-table` (1 · 104 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0027CB20` | 1,590,072 B (1.52 MiB) | `0.237` bits/B | 0 |
| `0x006BDA23` | 796,125 B (777.5 KiB) | `0.009` bits/B | 0 |
| `0x001A243C` | 743,404 B (726.0 KiB) | `6.883` bits/B | 0 |
| `0x000F2094` | 716,936 B (700.1 KiB) | `6.676` bits/B | 0 |
| `0x004F6E68` | 431,664 B (421.5 KiB) | `5.631` bits/B | 1 |

- **Download Asset Map:** [`AAPJ-r0-13119409b11008bd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAPJ-r0-13119409b11008bd.asset-map.json.gz) (118,508 B (115.7 KiB))

```sh
gzip -dk AAPJ-r0-13119409b11008bd.asset-map.json.gz && gbakit map verify rom.gba AAPJ-r0-13119409b11008bd.asset-map.json
gbakit assets export rom.gba --asset-map AAPJ-r0-13119409b11008bd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`7` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `3` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x585a42`, `0x5a25c4`, `0x631c70`, `0x635d1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
