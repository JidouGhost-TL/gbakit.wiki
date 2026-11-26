# Initial D - Another Stage

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AINJ-r0-b1684b7d6a678189.html)** · **[Save Format Map](Initial-D-Another-Stage-Save-map)**

- **Full Release Title:** Initial D - Another Stage (Japan)
- **Game Code / Family:** `AINJ` / `AIN`
- **Release Key:** `AINJ-r0-b1684b7d6a678189`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AINJ-r0-b1684b7d6a678189-boot.png) ![Loaded](screenshots/AINJ-r0-b1684b7d6a678189-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Initial D - Another Stage Save Map](Initial-D-Another-Stage-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/initial-d-another-stage/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 590,272 B (576.4 KiB) (7.04%) | 1,935 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,800 B (2.7 KiB) (0.03%) | 1 |
| **Unknown** | 7,795,536 B (7.43 MiB) (92.93%) | 1,893 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,829 |
| **Coverage %** | **7.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,939 / 3,829 (50.64%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,933 · 589,376 B (575.6 KiB)) · `audio.m4a-song-table` (1 · 704 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00648DF8` | 1,795,864 B (1.71 MiB) | `5.948` bits/B | 8 |
| `0x0052AB80` | 1,171,384 B (1.12 MiB) | `7.029` bits/B | 0 |
| `0x003D0A3C` | 325,060 B (317.4 KiB) | `5.949` bits/B | 0 |
| `0x0015204C` | 184,200 B (179.9 KiB) | `6.559` bits/B | 0 |
| `0x002E1A08` | 143,076 B (139.7 KiB) | `5.463` bits/B | 0 |

- **Download Asset Map:** [`AINJ-r0-b1684b7d6a678189.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AINJ-r0-b1684b7d6a678189.asset-map.json.gz) (220,311 B (215.1 KiB))

```sh
gzip -dk AINJ-r0-b1684b7d6a678189.asset-map.json.gz && gbakit map verify rom.gba AINJ-r0-b1684b7d6a678189.asset-map.json
gbakit assets export rom.gba --asset-map AINJ-r0-b1684b7d6a678189.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `541` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
