# Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANSJ-r0-b3324c9026ea88d3.html)** · **[Save Format Map](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon-Save-map)**

- **Full Release Title:** Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon (Japan)
- **Game Code / Family:** `ANSJ` / `ANS`
- **Release Key:** `ANSJ-r0-b3324c9026ea88d3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ANSJ-r0-b3324c9026ea88d3-boot.png) ![Loaded](screenshots/ANSJ-r0-b3324c9026ea88d3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Marie, Elie & Anis no Atelier - Soyokaze kara no Dengon Save Map](Marie-Elie-and-Anis-no-Atelier-Soyokaze-kara-no-Dengon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/marie-elie-and-anis-no-atelier-soyokaze-kara-no-dengon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 60,860 B (59.4 KiB) (0.73%) | 263 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,491,440 B (2.38 MiB) (29.70%) | 1 |
| **Unknown** | 5,836,308 B (5.57 MiB) (69.57%) | 257 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 521 |
| **Coverage %** | **30.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 281 / 521 (53.93%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (215 · 30,880 B (30.2 KiB)) · `compress.bios-lz77` (46 · 29,092 B (28.4 KiB)) · `audio.m4a-song-table` (1 · 696 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00220020` | 790,512 B (772.0 KiB) | `6.251` bits/B | 0 |
| `0x0018F500` | 431,876 B (421.8 KiB) | `6.358` bits/B | 0 |
| `0x0037E9E8` | 379,168 B (370.3 KiB) | `6.454` bits/B | 0 |
| `0x0054AE60` | 347,504 B (339.4 KiB) | `6.722` bits/B | 0 |
| `0x00410D80` | 276,404 B (269.9 KiB) | `5.588` bits/B | 0 |

- **Download Asset Map:** [`ANSJ-r0-b3324c9026ea88d3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANSJ-r0-b3324c9026ea88d3.asset-map.json.gz) (34,579 B (33.8 KiB))

```sh
gzip -dk ANSJ-r0-b3324c9026ea88d3.asset-map.json.gz && gbakit map verify rom.gba ANSJ-r0-b3324c9026ea88d3.asset-map.json
gbakit assets export rom.gba --asset-map ANSJ-r0-b3324c9026ea88d3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `36` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `1` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `6` `≥200`) · `66` relative `u32` TOCs · `233` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x078c28`, `0x347bbe`, `0x54e3ec`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
