# Super Robot Taisen - Original Generation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOGE-r0-01a80584a608bd8d.html)** · **[Save Format Map](Super-Robot-Taisen-Original-Generation-Save-map)**

- **Full Release Title:** Super Robot Taisen - Original Generation (USA)
- **Game Code / Family:** `AOGE` / `AOG`
- **Release Key:** `AOGE-r0-01a80584a608bd8d`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AOGE-r0-01a80584a608bd8d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Super Robot Taisen - Original Generation Save Map](Super-Robot-Taisen-Original-Generation-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-robot-taisen-original-generation/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 12,735,990 B (12.15 MiB) (75.91%) | 313 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 4,041,226 B (3.85 MiB) (24.09%) | 296 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 609 |
| **Coverage %** | **75.91%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 326 / 609 (53.53%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 12,348,972 B (11.78 MiB)) · `compress.bios-lz77` (53 · 350,290 B (342.1 KiB)) · `gfx.gba-palette` (257 · 35,104 B (34.3 KiB)) · `audio.m4a-song-table` (1 · 1,432 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002E192C` | 339,776 B (331.8 KiB) | `4.637` bits/B | 0 |
| `0x0028C208` | 206,572 B (201.7 KiB) | `4.623` bits/B | 0 |
| `0x001D083C` | 172,492 B (168.4 KiB) | `4.616` bits/B | 0 |
| `0x0037DB78` | 171,876 B (167.8 KiB) | `4.691` bits/B | 0 |
| `0x003AAA64` | 115,408 B (112.7 KiB) | `4.705` bits/B | 0 |

- **Download Asset Map:** [`AOGE-r0-01a80584a608bd8d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOGE-r0-01a80584a608bd8d.asset-map.json.gz) (37,725 B (36.8 KiB))

```sh
gzip -dk AOGE-r0-01a80584a608bd8d.asset-map.json.gz && gbakit map verify rom.gba AOGE-r0-01a80584a608bd8d.asset-map.json
gbakit assets export rom.gba --asset-map AOGE-r0-01a80584a608bd8d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`27` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `23` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `325` ROM pointer tables (`≥32` entries, `23` `≥200`) · `2` relative `u32` TOCs · `265` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
