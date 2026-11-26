# Premier Action Soccer

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAQP-r0-3160bd19a4794fe1.html)** · **[Save Format Map](Premier-Action-Soccer-Save-map)**

- **Full Release Title:** Premier Action Soccer (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BAQP` / `BAQ`
- **Release Key:** `BAQP-r0-3160bd19a4794fe1`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BAQP-r0-3160bd19a4794fe1-boot.png) ![Loaded](screenshots/BAQP-r0-3160bd19a4794fe1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Premier Action Soccer Save Map](Premier-Action-Soccer-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/premier-action-soccer/premier-action-soccer.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/premier-action-soccer/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `6` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,404,040 B (1.34 MiB) (16.74%) | 792 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 212,660 B (207.7 KiB) (2.54%) | 1 |
| **Unknown** | 6,771,908 B (6.46 MiB) (80.73%) | 440 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,233 |
| **Coverage %** | **19.27%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 824 / 1,233 (66.83%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (55 · 1,301,096 B (1.24 MiB)) · `gfx.gba-palette` (736 · 102,752 B (100.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E0DD6` | 2,841,576 B (2.71 MiB) | `6.289` bits/B | 1 |
| `0x000000C0` | 442,708 B (432.3 KiB) | `6.207` bits/B | 0 |
| `0x00693714` | 281,796 B (275.2 KiB) | `2.082` bits/B | 0 |
| `0x00799BAC` | 206,240 B (201.4 KiB) | `0.955` bits/B | 0 |
| `0x0007ACB0` | 203,132 B (198.4 KiB) | `4.228` bits/B | 0 |

- **Download Asset Map:** [`BAQP-r0-3160bd19a4794fe1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BAQP-r0-3160bd19a4794fe1.asset-map.json.gz) (71,787 B (70.1 KiB))

```sh
gzip -dk BAQP-r0-3160bd19a4794fe1.asset-map.json.gz && gbakit map verify rom.gba BAQP-r0-3160bd19a4794fe1.asset-map.json
gbakit assets export rom.gba --asset-map BAQP-r0-3160bd19a4794fe1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`30` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `37` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
