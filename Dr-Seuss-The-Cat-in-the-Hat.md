# Dr. Seuss' The Cat in the Hat

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQTE-r0-6259e10489779d8e.html)** · **[Save Format Map](Dr-Seuss-The-Cat-in-the-Hat-Save-map)**

- **Full Release Title:** Dr. Seuss' The Cat in the Hat (USA)
- **Game Code / Family:** `AQTE` / `AQT`
- **Release Key:** `AQTE-r0-6259e10489779d8e`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dr. Seuss' The Cat in the Hat Save Map](Dr-Seuss-The-Cat-in-the-Hat-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dr-seuss-the-cat-in-the-hat/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `332` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,056,001 B (1.01 MiB) (25.18%) | 484 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 471,256 B (460.2 KiB) (11.24%) | 1 |
| **Unknown** | 2,667,047 B (2.54 MiB) (63.59%) | 413 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 898 |
| **Coverage %** | **36.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 504 / 898 (56.12%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (334 · 1,028,985 B (1004.9 KiB)) · `gfx.gba-palette` (148 · 25,856 B (25.2 KiB)) · `audio.m4a-song-table` (1 · 968 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00090DA8` | 250,248 B (244.4 KiB) | `6.568` bits/B | 0 |
| `0x00226650` | 107,284 B (104.8 KiB) | `5.177` bits/B | 0 |
| `0x00180460` | 106,060 B (103.6 KiB) | `3.773` bits/B | 0 |
| `0x00255534` | 105,836 B (103.4 KiB) | `4.646` bits/B | 0 |
| `0x0006C698` | 88,428 B (86.4 KiB) | `5.375` bits/B | 0 |

- **Download Asset Map:** [`AQTE-r0-6259e10489779d8e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AQTE-r0-6259e10489779d8e.asset-map.json.gz) (44,472 B (43.4 KiB))

```sh
gzip -dk AQTE-r0-6259e10489779d8e.asset-map.json.gz && gbakit map verify rom.gba AQTE-r0-6259e10489779d8e.asset-map.json
gbakit assets export rom.gba --asset-map AQTE-r0-6259e10489779d8e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `47` · Huffman `0x13`: `6` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `5` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `180` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3586a0`, `0x386006`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
