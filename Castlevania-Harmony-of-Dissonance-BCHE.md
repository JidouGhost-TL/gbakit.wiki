# Castlevania - Harmony of Dissonance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCHE-r0-85e0a40de22783ba.html)** · **[Save Format Map](Castlevania-Harmony-of-Dissonance-BCHE-Save-map)**

- **Full Release Title:** Castlevania - Harmony of Dissonance (USA)
- **Game Code / Family:** `BCHE` / `BCH`
- **Release Key:** `BCHE-r0-85e0a40de22783ba`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `None / unknown`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Castlevania - Harmony of Dissonance Save Map](Castlevania-Harmony-of-Dissonance-BCHE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-harmony-of-dissonance-bche/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BCHE` (`BCHE-r0-1c38dba4b01694b4`, header family `BCH`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,086,135 B (1.04 MiB) (12.95%) | 461 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 46,080 B (45.0 KiB) (0.55%) | 1 |
| **Unknown** | 7,256,393 B (6.92 MiB) (86.50%) | 329 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 791 |
| **Coverage %** | **13.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 484 / 791 (61.19%) | — |

- **Top Identified Formats:** `audio.gax-sample` (118 · 1,032,511 B (1008.3 KiB)) · `gfx.gba-palette` (341 · 53,152 B (51.9 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00540490` | 656,332 B (640.9 KiB) | `5.822` bits/B | 0 |
| `0x00455798` | 635,096 B (620.2 KiB) | `6.140` bits/B | 0 |
| `0x00710890` | 524,240 B (512.0 KiB) | `3.635` bits/B | 0 |
| `0x00790880` | 410,496 B (400.9 KiB) | `5.293` bits/B | 0 |
| `0x004F0890` | 326,624 B (319.0 KiB) | `6.451` bits/B | 1 |

- **Download Asset Map:** [`BCHE-r0-1c38dba4b01694b4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCHE-r0-1c38dba4b01694b4.asset-map.json.gz) (49,008 B (47.9 KiB))

```sh
gzip -dk BCHE-r0-1c38dba4b01694b4.asset-map.json.gz && gbakit map verify rom.gba BCHE-r0-1c38dba4b01694b4.asset-map.json
gbakit assets export rom.gba --asset-map BCHE-r0-1c38dba4b01694b4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`8` ASCII strings · `13` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `0` `≥200`) · `169` relative `u32` TOCs · `372` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
