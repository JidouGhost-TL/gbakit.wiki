# Jonny Moseley Mad Trix

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJME-r0-32fe927b16c18f7d.html)** · **[Save Format Map](Jonny-Moseley-Mad-Trix-Save-map)**

- **Full Release Title:** Jonny Moseley Mad Trix (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AJME` / `AJM`
- **Release Key:** `AJME-r0-32fe927b16c18f7d`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJME-r0-32fe927b16c18f7d-boot.png) ![Loaded](screenshots/AJME-r0-32fe927b16c18f7d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jonny Moseley Mad Trix Save Map](Jonny-Moseley-Mad-Trix-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jonny-moseley-mad-trix/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 131,745 B (128.7 KiB) (1.57%) | 131 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,133,244 B (1.08 MiB) (13.51%) | 1 |
| **Unknown** | 7,123,619 B (6.79 MiB) (84.92%) | 121 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 253 |
| **Coverage %** | **15.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 127 / 253 (50.20%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (12 · 125,377 B (122.4 KiB)) · `gfx.gba-palette` (118 · 6,176 B (6.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003B813C` | 1,754,856 B (1.67 MiB) | `3.412` bits/B | 0 |
| `0x005E8028` | 799,322 B (780.6 KiB) | `6.568` bits/B | 0 |
| `0x00021140` | 420,124 B (410.3 KiB) | `0.999` bits/B | 0 |
| `0x00354664` | 407,768 B (398.2 KiB) | `4.444` bits/B | 0 |
| `0x00255448` | 301,496 B (294.4 KiB) | `5.896` bits/B | 0 |

- **Download Asset Map:** [`AJME-r0-32fe927b16c18f7d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJME-r0-32fe927b16c18f7d.asset-map.json.gz) (17,656 B (17.2 KiB))

```sh
gzip -dk AJME-r0-32fe927b16c18f7d.asset-map.json.gz && gbakit map verify rom.gba AJME-r0-32fe927b16c18f7d.asset-map.json
gbakit assets export rom.gba --asset-map AJME-r0-32fe927b16c18f7d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Minimal / tile-graphic UI text (`17` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `435` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x686df4`, `0x6b734c`, `0x6b7818`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
