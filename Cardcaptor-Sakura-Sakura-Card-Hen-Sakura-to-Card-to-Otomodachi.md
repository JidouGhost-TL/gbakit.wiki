# Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKSJ-r0-41ddbeb05c16f069.html)** · **[Save Format Map](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi-Save-map)**

- **Full Release Title:** Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi (Japan)
- **Game Code / Family:** `BKSJ` / `BKS`
- **Release Key:** `BKSJ-r0-41ddbeb05c16f069`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BKSJ-r0-41ddbeb05c16f069-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Cardcaptor Sakura - Sakura Card Hen - Sakura to Card to Otomodachi Save Map](Cardcaptor-Sakura-Sakura-Card-Hen-Sakura-to-Card-to-Otomodachi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cardcaptor-sakura-sakura-card-hen-sakura-to-card-to-otomodachi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1834` · RLE (`0x30`): `136` · Compressed Pointer Tables: `42` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BKSJ` (`BKSJ-r1-84021de77d82e9e8`, header family `BKS`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,603,094 B (6.30 MiB) (39.36%) | 2,742 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,048 B (2.0 KiB) (0.01%) | 1 |
| **Unknown** | 10,172,074 B (9.70 MiB) (60.63%) | 2,133 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,876 |
| **Coverage %** | **39.37%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,809 / 4,876 (57.61%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,042 · 5,263,477 B (5.02 MiB)) · `compress.bios-rle` (125 · 1,022,821 B (998.8 KiB)) · `gfx.gba-palette` (1,570 · 239,840 B (234.2 KiB)) · `compress.bios-huffman` (3 · 75,580 B (73.8 KiB)) · `audio.m4a-song-table` (1 · 1,184 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00963817` | 6,930,409 B (6.61 MiB) | `7.016` bits/B | 0 |
| `0x00193820` | 1,005,564 B (982.0 KiB) | `6.751` bits/B | 0 |
| `0x00152A68` | 194,992 B (190.4 KiB) | `6.731` bits/B | 0 |
| `0x00120D04` | 131,844 B (128.8 KiB) | `7.184` bits/B | 0 |
| `0x000BBCCC` | 77,588 B (75.8 KiB) | `6.288` bits/B | 0 |

- **Download Asset Map:** [`BKSJ-r1-84021de77d82e9e8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BKSJ-r1-84021de77d82e9e8.asset-map.json.gz) (253,821 B (247.9 KiB))

```sh
gzip -dk BKSJ-r1-84021de77d82e9e8.asset-map.json.gz && gbakit map verify rom.gba BKSJ-r1-84021de77d82e9e8.asset-map.json
gbakit assets export rom.gba --asset-map BKSJ-r1-84021de77d82e9e8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`27` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `9` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `95` ROM pointer tables (`≥32` entries, `6` `≥200`) · `13` relative `u32` TOCs · `252` OAM metasprite hits · FourCC archives: `PFS `
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x14c932`, `0x1860f2`, `0x187508`, `0x2103e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
