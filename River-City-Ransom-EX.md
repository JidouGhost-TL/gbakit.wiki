# River City Ransom EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDTE-r0-c23ac5c8d3f20d44.html)** · **[Save Format Map](River-City-Ransom-EX-Save-map)**

- **Full Release Title:** River City Ransom EX (USA)
- **Game Code / Family:** `BDTE` / `BDT`
- **Release Key:** `BDTE-r0-c23ac5c8d3f20d44`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BDTE-r0-c23ac5c8d3f20d44-boot.png) ![Loaded](screenshots/BDTE-r0-c23ac5c8d3f20d44-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[River City Ransom EX Save Map](River-City-Ransom-EX-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/river-city-ransom-ex/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 168,466 B (164.5 KiB) (4.02%) | 3,247 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 571,852 B (558.4 KiB) (13.63%) | 1 |
| **Unknown** | 3,453,986 B (3.29 MiB) (82.35%) | 2,919 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 6,167 |
| **Coverage %** | **17.65%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,643 / 6,167 (59.07%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (3,244 · 166,208 B (162.3 KiB)) · `audio.m4a-song-table` (1 · 1,784 B (1.7 KiB)) · `compress.bios-huffman` (1 · 282 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B0C0C` | 1,135,736 B (1.08 MiB) | `5.458` bits/B | 0 |
| `0x002C677C` | 712,376 B (695.7 KiB) | `5.859` bits/B | 8 |
| `0x00167C18` | 274,368 B (267.9 KiB) | `4.097` bits/B | 1 |
| `0x00070624` | 136,468 B (133.3 KiB) | `6.211` bits/B | 0 |
| `0x00091B58` | 114,616 B (111.9 KiB) | `6.037` bits/B | 0 |

- **Download Asset Map:** [`BDTE-r0-c23ac5c8d3f20d44.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDTE-r0-c23ac5c8d3f20d44.asset-map.json.gz) (295,134 B (288.2 KiB))

```sh
gzip -dk BDTE-r0-c23ac5c8d3f20d44.asset-map.json.gz && gbakit map verify rom.gba BDTE-r0-c23ac5c8d3f20d44.asset-map.json
gbakit assets export rom.gba --asset-map BDTE-r0-c23ac5c8d3f20d44.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x2) (`21` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `9` `≥200`) · `2` relative `u32` TOCs · `391` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
