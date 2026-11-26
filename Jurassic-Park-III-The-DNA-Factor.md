# Jurassic Park III - The DNA Factor

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADNE-r0-f64ce8312563eea4.html)** · **[Save Format Map](Jurassic-Park-III-The-DNA-Factor-Save-map)**

- **Full Release Title:** Jurassic Park III - The DNA Factor (USA)
- **Game Code / Family:** `ADNE` / `ADN`
- **Release Key:** `ADNE-r0-f64ce8312563eea4`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jurassic Park III - The DNA Factor Save Map](Jurassic-Park-III-The-DNA-Factor-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jurassic-park-iii-the-dna-factor/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,321,904 B (2.21 MiB) (27.68%) | 1,112 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,183,996 B (1.13 MiB) (14.11%) | 1 |
| **Unknown** | 4,882,708 B (4.66 MiB) (58.21%) | 1,085 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,198 |
| **Coverage %** | **41.79%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 957 / 2,198 (43.54%) | — |

- **Top Identified Formats:** `audio.konami-sample` (174 · 2,024,368 B (1.93 MiB)) · `gfx.gba-palette` (937 · 297,344 B (290.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0031BD70` | 189,908 B (185.5 KiB) | `7.553` bits/B | 0 |
| `0x004BA6A4` | 171,724 B (167.7 KiB) | `4.571` bits/B | 0 |
| `0x00484968` | 142,140 B (138.8 KiB) | `5.147` bits/B | 0 |
| `0x0060E2BC` | 122,848 B (120.0 KiB) | `0.286` bits/B | 0 |
| `0x00506B10` | 116,468 B (113.7 KiB) | `2.874` bits/B | 0 |

- **Download Asset Map:** [`ADNE-r0-f64ce8312563eea4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ADNE-r0-f64ce8312563eea4.asset-map.json.gz) (119,174 B (116.4 KiB))

```sh
gzip -dk ADNE-r0-f64ce8312563eea4.asset-map.json.gz && gbakit map verify rom.gba ADNE-r0-f64ce8312563eea4.asset-map.json
gbakit assets export rom.gba --asset-map ADNE-r0-f64ce8312563eea4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`308` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `5` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `83` ROM pointer tables (`≥32` entries, `12` `≥200`) · `6` relative `u32` TOCs · `354` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x050100`, `0x0d04f0`, `0x0fb49e`, `0x17e20a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
