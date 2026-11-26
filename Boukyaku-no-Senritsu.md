# Boukyaku no Senritsu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBSJ-r0-de82f7cfd0a3218a.html)** · **[Save Format Map](Boukyaku-no-Senritsu-Save-map)**

- **Full Release Title:** Boukyaku no Senritsu (Japan)
- **Game Code / Family:** `BBSJ` / `BBS`
- **Release Key:** `BBSJ-r0-de82f7cfd0a3218a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBSJ-r0-de82f7cfd0a3218a-boot.png) ![Loaded](screenshots/BBSJ-r0-de82f7cfd0a3218a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Boukyaku no Senritsu Save Map](Boukyaku-no-Senritsu-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/boukyaku-no-senritsu/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,619,612 B (2.50 MiB) (31.23%) | 3,167 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 13,280 B (13.0 KiB) (0.16%) | 1 |
| **Unknown** | 5,755,716 B (5.49 MiB) (68.61%) | 2,462 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,630 |
| **Coverage %** | **31.39%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 3,324 / 5,630 (59.04%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1,820 · 1,599,106 B (1.53 MiB)) · `compress.bios-lz77` (127 · 850,114 B (830.2 KiB)) · `gfx.gba-palette` (1,218 · 168,576 B (164.6 KiB)) · `audio.m4a-song-table` (1 · 1,624 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x005068C4` | 3,105,628 B (2.96 MiB) | `6.911` bits/B | 2 |
| `0x0015223C` | 253,380 B (247.4 KiB) | `5.842` bits/B | 0 |
| `0x00122754` | 191,924 B (187.4 KiB) | `5.489` bits/B | 0 |
| `0x000DD120` | 146,240 B (142.8 KiB) | `5.959` bits/B | 0 |
| `0x00030BA0` | 143,488 B (140.1 KiB) | `6.792` bits/B | 0 |

- **Download Asset Map:** [`BBSJ-r0-de82f7cfd0a3218a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBSJ-r0-de82f7cfd0a3218a.asset-map.json.gz) (270,873 B (264.5 KiB))

```sh
gzip -dk BBSJ-r0-de82f7cfd0a3218a.asset-map.json.gz && gbakit map verify rom.gba BBSJ-r0-de82f7cfd0a3218a.asset-map.json
gbakit assets export rom.gba --asset-map BBSJ-r0-de82f7cfd0a3218a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`16` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `8` · RLE `0x14/15`: `51`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `4` `≥200`) · `3` relative `u32` TOCs · `361` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x114348`, `0x11555e`, `0x132a8a`, `0x13a15a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
