# Ed, Edd n Eddy - Jawbreakers!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE3E-r0-16e771542c2db172.html)** · **[Save Format Map](Ed-Edd-n-Eddy-Jawbreakers-Save-map)**

- **Full Release Title:** Ed, Edd n Eddy - Jawbreakers! (USA)
- **Game Code / Family:** `AE3E` / `AE3`
- **Release Key:** `AE3E-r0-16e771542c2db172`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AE3E-r0-16e771542c2db172-boot.png) ![Loaded](screenshots/AE3E-r0-16e771542c2db172-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ed, Edd n Eddy - Jawbreakers! Save Map](Ed-Edd-n-Eddy-Jawbreakers-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ed-edd-n-eddy-jawbreakers/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `6` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AE3E` (`AE3E-r1-86a43ff6847a7830`, header family `AE3`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 362,712 B (354.2 KiB) (8.65%) | 1,831 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 73,220 B (71.5 KiB) (1.75%) | 1 |
| **Unknown** | 3,758,372 B (3.58 MiB) (89.61%) | 1,448 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,280 |
| **Coverage %** | **10.39%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,391 / 3,280 (72.90%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,823 · 286,816 B (280.1 KiB)) · `compress.bios-rle` (5 · 70,435 B (68.8 KiB)) · `compress.bios-lz77` (1 · 4,589 B (4.5 KiB)) · `audio.m4a-song-table` (1 · 680 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000760C0` | 189,152 B (184.7 KiB) | `6.928` bits/B | 0 |
| `0x00270A34` | 162,276 B (158.5 KiB) | `5.311` bits/B | 0 |
| `0x00037920` | 152,304 B (148.7 KiB) | `6.572` bits/B | 8 |
| `0x00298618` | 131,712 B (128.6 KiB) | `5.591` bits/B | 0 |
| `0x0000C5A0` | 88,292 B (86.2 KiB) | `6.577` bits/B | 0 |

- **Download Asset Map:** [`AE3E-r1-86a43ff6847a7830.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AE3E-r1-86a43ff6847a7830.asset-map.json.gz) (180,492 B (176.3 KiB))

```sh
gzip -dk AE3E-r1-86a43ff6847a7830.asset-map.json.gz && gbakit map verify rom.gba AE3E-r1-86a43ff6847a7830.asset-map.json
gbakit assets export rom.gba --asset-map AE3E-r1-86a43ff6847a7830.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`570` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `444` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
