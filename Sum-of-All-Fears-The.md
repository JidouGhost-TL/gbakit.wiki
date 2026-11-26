# Sum of All Fears, The

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AA6E-r0-0a1b8862cf09f264.html)** · **[Save Format Map](Sum-of-All-Fears-The-Save-map)**

- **Full Release Title:** Sum of All Fears, The (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `AA6E` / `AA6`
- **Release Key:** `AA6E-r0-0a1b8862cf09f264`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AA6E-r0-0a1b8862cf09f264-boot.png) ![Loaded](screenshots/AA6E-r0-0a1b8862cf09f264-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sum of All Fears, The Save Map](Sum-of-All-Fears-The-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sum-of-all-fears-the/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 13,248 B (12.9 KiB) (0.16%) | 154 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 331,624 B (323.9 KiB) (3.95%) | 1 |
| **Unknown** | 8,043,736 B (7.67 MiB) (95.89%) | 143 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 298 |
| **Coverage %** | **4.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 161 / 298 (54.03%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (153 · 13,056 B (12.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002A3334` | 1,234,184 B (1.18 MiB) | `6.833` bits/B | 0 |
| `0x0068485C` | 977,356 B (954.4 KiB) | `6.562` bits/B | 0 |
| `0x00570028` | 589,784 B (576.0 KiB) | `5.652` bits/B | 0 |
| `0x00161128` | 588,248 B (574.5 KiB) | `6.095` bits/B | 0 |
| `0x00410020` | 526,376 B (514.0 KiB) | `4.782` bits/B | 0 |

- **Download Asset Map:** [`AA6E-r0-0a1b8862cf09f264.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AA6E-r0-0a1b8862cf09f264.asset-map.json.gz) (18,735 B (18.3 KiB))

```sh
gzip -dk AA6E-r0-0a1b8862cf09f264.asset-map.json.gz && gbakit map verify rom.gba AA6E-r0-0a1b8862cf09f264.asset-map.json
gbakit assets export rom.gba --asset-map AA6E-r0-0a1b8862cf09f264.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`805` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `11` · RLE `0x14/15`: `9`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `0` `≥200`) · `26` relative `u32` TOCs · `336` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x5b298c`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05c5bc`, `0x05c73e`, `0x0ba138`, `0x0ba65c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
