# Monster Jam - Maximum Destruction

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJAE-r0-8c578d2de396bc09.html)** · **[Save Format Map](Monster-Jam-Maximum-Destruction-Save-map)**

- **Full Release Title:** Monster Jam - Maximum Destruction (USA)
- **Game Code / Family:** `AJAE` / `AJA`
- **Release Key:** `AJAE-r0-8c578d2de396bc09`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AJAE-r0-8c578d2de396bc09-boot.png) ![Loaded](screenshots/AJAE-r0-8c578d2de396bc09-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Jam - Maximum Destruction Save Map](Monster-Jam-Maximum-Destruction-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-jam-maximum-destruction/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,040,264 B (1015.9 KiB) (12.40%) | 314 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 588,812 B (575.0 KiB) (7.02%) | 1 |
| **Unknown** | 6,759,532 B (6.45 MiB) (80.58%) | 291 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 606 |
| **Coverage %** | **19.42%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 297 / 606 (49.01%) | — |

- **Top Identified Formats:** `audio.konami-sample` (71 · 970,888 B (948.1 KiB)) · `gfx.gba-palette` (242 · 69,184 B (67.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000597B4` | 2,629,272 B (2.51 MiB) | `3.104` bits/B | 1 |
| `0x002DF900` | 1,019,724 B (995.8 KiB) | `3.381` bits/B | 0 |
| `0x00000618` | 130,284 B (127.2 KiB) | `6.660` bits/B | 0 |
| `0x00423CB0` | 128,832 B (125.8 KiB) | `3.801` bits/B | 0 |
| `0x00516714` | 122,320 B (119.5 KiB) | `4.515` bits/B | 1 |

- **Download Asset Map:** [`AJAE-r0-8c578d2de396bc09.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJAE-r0-8c578d2de396bc09.asset-map.json.gz) (39,822 B (38.9 KiB))

```sh
gzip -dk AJAE-r0-8c578d2de396bc09.asset-map.json.gz && gbakit map verify rom.gba AJAE-r0-8c578d2de396bc09.asset-map.json
gbakit assets export rom.gba --asset-map AJAE-r0-8c578d2de396bc09.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`44` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `46` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `1` `≥200`) · `12` relative `u32` TOCs · `171` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4e1374`, `0x589b52`, `0x6cea3c`, `0x726a84`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
