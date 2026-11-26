# Spy Kids Challenger

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2KE-r0-d78611cd8f414661.html)** · **[Save Format Map](Spy-Kids-Challenger-Save-map)**

- **Full Release Title:** Spy Kids Challenger (USA)
- **Game Code / Family:** `A2KE` / `A2K`
- **Release Key:** `A2KE-r0-d78611cd8f414661`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2KE-r0-d78611cd8f414661-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spy Kids Challenger Save Map](Spy-Kids-Challenger-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spy-kids-challenger/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 68,104 B (66.5 KiB) (1.62%) | 542 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 289,676 B (282.9 KiB) (6.91%) | 1 |
| **Unknown** | 3,836,524 B (3.66 MiB) (91.47%) | 507 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,050 |
| **Coverage %** | **8.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 554 / 1,050 (52.76%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (539 · 67,168 B (65.6 KiB)) · `audio.m4a-song-table` (1 · 464 B) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E170C` | 1,019,784 B (995.9 KiB) | `6.956` bits/B | 0 |
| `0x00318B68` | 174,292 B (170.2 KiB) | `2.435` bits/B | 0 |
| `0x002DC47C` | 143,664 B (140.3 KiB) | `6.948` bits/B | 0 |
| `0x00347F64` | 140,404 B (137.1 KiB) | `2.785` bits/B | 0 |
| `0x00072A28` | 127,200 B (124.2 KiB) | `2.092` bits/B | 0 |

- **Download Asset Map:** [`A2KE-r0-d78611cd8f414661.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2KE-r0-d78611cd8f414661.asset-map.json.gz) (65,724 B (64.2 KiB))

```sh
gzip -dk A2KE-r0-d78611cd8f414661.asset-map.json.gz && gbakit map verify rom.gba A2KE-r0-d78611cd8f414661.asset-map.json
gbakit assets export rom.gba --asset-map A2KE-r0-d78611cd8f414661.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `55` relative `u32` TOCs · `389` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
