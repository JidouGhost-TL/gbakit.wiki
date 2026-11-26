# Sister Princess - RePure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4PJ-r0-99489142a45d4287.html)** · **[Save Format Map](Sister-Princess-RePure-Save-map)**

- **Full Release Title:** Sister Princess - RePure (Japan)
- **Game Code / Family:** `A4PJ` / `A4P`
- **Release Key:** `A4PJ-r0-99489142a45d4287`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4PJ-r0-99489142a45d4287-boot.png) ![Loaded](screenshots/A4PJ-r0-99489142a45d4287-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sister Princess - RePure Save Map](Sister-Princess-RePure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sister-princess-repure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1458` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 520,999 B (508.8 KiB) (6.21%) | 881 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 850,444 B (830.5 KiB) (10.14%) | 1 |
| **Unknown** | 7,017,165 B (6.69 MiB) (83.65%) | 855 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,737 |
| **Coverage %** | **16.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 916 / 1,737 (52.73%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (86 · 452,787 B (442.2 KiB)) · `gfx.gba-palette` (782 · 38,944 B (38.0 KiB)) · `compress.bios-huffman` (1 · 24,718 B (24.1 KiB)) · `studio.is-asc03` (10 · 2,662 B (2.6 KiB)) · `audio.m4a-song-table` (1 · 1,696 B (1.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006BF14C` | 462,928 B (452.1 KiB) | `5.781` bits/B | 0 |
| `0x00069B04` | 306,640 B (299.5 KiB) | `5.609` bits/B | 0 |
| `0x000B48F4` | 229,788 B (224.4 KiB) | `5.546` bits/B | 0 |
| `0x006907DC` | 190,800 B (186.3 KiB) | `5.728` bits/B | 1 |
| `0x000ECAB0` | 105,852 B (103.4 KiB) | `5.762` bits/B | 0 |

- **Download Asset Map:** [`A4PJ-r0-99489142a45d4287.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4PJ-r0-99489142a45d4287.asset-map.json.gz) (110,450 B (107.9 KiB))

```sh
gzip -dk A4PJ-r0-99489142a45d4287.asset-map.json.gz && gbakit map verify rom.gba A4PJ-r0-99489142a45d4287.asset-map.json
gbakit assets export rom.gba --asset-map A4PJ-r0-99489142a45d4287.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `23` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x053b9c`, `0x0668ae`, `0x07b274`, `0x07b518`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
