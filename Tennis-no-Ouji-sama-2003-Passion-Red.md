# Tennis no Ouji-sama 2003 - Passion Red

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8RJ-r0-a963094427ad0c2c.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2003-Passion-Red-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2003 - Passion Red (Japan)
- **Game Code / Family:** `A8RJ` / `A8R`
- **Release Key:** `A8RJ-r0-a963094427ad0c2c`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8RJ-r0-a963094427ad0c2c-boot.png) ![Loaded](screenshots/A8RJ-r0-a963094427ad0c2c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2003 - Passion Red Save Map](Tennis-no-Ouji-sama-2003-Passion-Red-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2003-passion-red/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `161` · RLE (`0x30`): `0` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 7,297,243 B (6.96 MiB) (43.49%) | 2,064 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 762,477 B (744.6 KiB) (4.54%) | 1 |
| **Unknown** | 8,717,496 B (8.31 MiB) (51.96%) | 1,982 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,047 |
| **Coverage %** | **48.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,876 / 4,047 (46.36%) | — |

- **Top Identified Formats:** `audio.konami-sample` (489 · 5,740,798 B (5.47 MiB)) · `compress.bios-lz77` (161 · 1,131,357 B (1.08 MiB)) · `gfx.gba-palette` (1,413 · 424,896 B (414.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x009808DC` | 144,868 B (141.5 KiB) | `5.312` bits/B | 0 |
| `0x00030820` | 128,212 B (125.2 KiB) | `6.092` bits/B | 0 |
| `0x009AC588` | 63,300 B (61.8 KiB) | `5.635` bits/B | 0 |
| `0x000117BC` | 58,424 B (57.1 KiB) | `6.122` bits/B | 0 |
| `0x008B6A04` | 57,876 B (56.5 KiB) | `4.106` bits/B | 0 |

- **Download Asset Map:** [`A8RJ-r0-a963094427ad0c2c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8RJ-r0-a963094427ad0c2c.asset-map.json.gz) (235,300 B (229.8 KiB))

```sh
gzip -dk A8RJ-r0-a963094427ad0c2c.asset-map.json.gz && gbakit map verify rom.gba A8RJ-r0-a963094427ad0c2c.asset-map.json
gbakit assets export rom.gba --asset-map A8RJ-r0-a963094427ad0c2c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`16` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `3` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `260` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x516188`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000670`, `0x0006f0`, `0x00071c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc4`, `0x02284c`, `0x029d98`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0312f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x032778`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d9d38`, `0x0f77e6`, `0x2a51e6`, `0x2a9bd0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
