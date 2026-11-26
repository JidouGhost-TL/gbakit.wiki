# Shining Force - Resurrection of the Dark Dragon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AF5E-r0-33bcb4f2b3591187.html)** · **[Save Format Map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map)**

- **Full Release Title:** Shining Force - Resurrection of the Dark Dragon (USA)
- **Game Code / Family:** `AF5E` / `AF5`
- **Release Key:** `AF5E-r0-33bcb4f2b3591187`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AF5E-r0-33bcb4f2b3591187-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shining Force - Resurrection of the Dark Dragon Save Map](Shining-Force-Resurrection-of-the-Dark-Dragon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shining-force-resurrection-of-the-dark-dragon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 299,128 B (292.1 KiB) (3.57%) | 918 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 52,176 B (51.0 KiB) (0.62%) | 1 |
| **Unknown** | 8,037,304 B (7.66 MiB) (95.81%) | 901 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,820 |
| **Coverage %** | **4.19%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 934 / 1,820 (51.32%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (916 · 297,632 B (290.7 KiB)) · `audio.m4a-song-table` (1 · 1,304 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00421284` | 470,404 B (459.4 KiB) | `6.993` bits/B | 0 |
| `0x005B3AAC` | 345,600 B (337.5 KiB) | `2.846` bits/B | 0 |
| `0x00646950` | 300,736 B (293.7 KiB) | `7.418` bits/B | 0 |
| `0x00131330` | 283,308 B (276.7 KiB) | `7.338` bits/B | 0 |
| `0x00494208` | 247,360 B (241.6 KiB) | `6.966` bits/B | 0 |

- **Download Asset Map:** [`AF5E-r0-33bcb4f2b3591187.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AF5E-r0-33bcb4f2b3591187.asset-map.json.gz) (112,472 B (109.8 KiB))

```sh
gzip -dk AF5E-r0-33bcb4f2b3591187.asset-map.json.gz && gbakit map verify rom.gba AF5E-r0-33bcb4f2b3591187.asset-map.json
gbakit assets export rom.gba --asset-map AF5E-r0-33bcb4f2b3591187.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) · custom 1-byte charmap (base 'A' = 0x48) (`11` ASCII strings · `42` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `7` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `79` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `149` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0893dc`, `0x0fac00`, `0x1022b8`, `0x10e1c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
