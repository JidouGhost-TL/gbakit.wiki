# Rayman - Raving Rabbids

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQ3E-r0-63d5d491ceda6bdf.html)** · **[Save Format Map](Rayman-Raving-Rabbids-Save-map)**

- **Full Release Title:** Rayman - Raving Rabbids (USA) (En,Fr,Es)
- **Game Code / Family:** `BQ3E` / `BQ3`
- **Release Key:** `BQ3E-r0-63d5d491ceda6bdf`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rayman - Raving Rabbids Save Map](Rayman-Raving-Rabbids-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-raving-rabbids/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,361,952 B (6.07 MiB) (37.92%) | 905 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 665,384 B (649.8 KiB) (3.97%) | 1 |
| **Unknown** | 9,749,880 B (9.30 MiB) (58.11%) | 482 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,388 |
| **Coverage %** | **41.89%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 926 / 1,388 (66.71%) | — |

- **Top Identified Formats:** `audio.gax-sample` (327 · 6,264,808 B (5.97 MiB)) · `gfx.gba-palette` (576 · 96,672 B (94.4 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0081C680` | 2,972,808 B (2.84 MiB) | `7.290` bits/B | 0 |
| `0x00D1B34C` | 1,203,864 B (1.15 MiB) | `4.805` bits/B | 0 |
| `0x00E4F020` | 789,600 B (771.1 KiB) | `7.108` bits/B | 0 |
| `0x00781020` | 596,608 B (582.6 KiB) | `7.783` bits/B | 0 |
| `0x00717120` | 433,888 B (423.7 KiB) | `6.425` bits/B | 0 |

- **Download Asset Map:** [`BQ3E-r0-63d5d491ceda6bdf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BQ3E-r0-63d5d491ceda6bdf.asset-map.json.gz) (69,808 B (68.2 KiB))

```sh
gzip -dk BQ3E-r0-63d5d491ceda6bdf.asset-map.json.gz && gbakit map verify rom.gba BQ3E-r0-63d5d491ceda6bdf.asset-map.json
gbakit assets export rom.gba --asset-map BQ3E-r0-63d5d491ceda6bdf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,003` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `3` `≥200`) · `43` relative `u32` TOCs · `340` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0xc150be`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x675720`, `0x781188`, `0x78a77e`, `0x80117a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
