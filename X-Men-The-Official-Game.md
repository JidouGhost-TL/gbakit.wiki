# X-Men - The Official Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3XE-r0-f825af4f1a188968.html)** · **[Save Format Map](X-Men-The-Official-Game-Save-map)**

- **Full Release Title:** X-Men - The Official Game (USA)
- **Game Code / Family:** `B3XE` / `B3X`
- **Release Key:** `B3XE-r0-f825af4f1a188968`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3XE-r0-f825af4f1a188968-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[X-Men - The Official Game Save Map](X-Men-The-Official-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/x-men-the-official-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,236,145 B (1.18 MiB) (14.74%) | 522 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 342,293 B (334.3 KiB) (4.08%) | 1 |
| **Unknown** | 6,810,170 B (6.49 MiB) (81.18%) | 358 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 881 |
| **Coverage %** | **18.82%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 532 / 881 (60.39%) | — |

- **Top Identified Formats:** `audio.gax-sample` (134 · 1,181,561 B (1.13 MiB)) · `gfx.gba-palette` (386 · 54,112 B (52.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002F27A0` | 2,218,160 B (2.12 MiB) | `4.943` bits/B | 0 |
| `0x005B003C` | 400,336 B (391.0 KiB) | `3.396` bits/B | 0 |
| `0x00530864` | 290,972 B (284.2 KiB) | `3.377` bits/B | 0 |
| `0x00220C40` | 273,640 B (267.2 KiB) | `5.066` bits/B | 0 |
| `0x006D088C` | 259,988 B (253.9 KiB) | `3.702` bits/B | 0 |

- **Download Asset Map:** [`B3XE-r0-f825af4f1a188968.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3XE-r0-f825af4f1a188968.asset-map.json.gz) (58,266 B (56.9 KiB))

```sh
gzip -dk B3XE-r0-f825af4f1a188968.asset-map.json.gz && gbakit map verify rom.gba B3XE-r0-f825af4f1a188968.asset-map.json
gbakit assets export rom.gba --asset-map B3XE-r0-f825af4f1a188968.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,803` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `2` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `98` ROM pointer tables (`≥32` entries, `1` `≥200`) · `51` relative `u32` TOCs · `329` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
