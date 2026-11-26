# Catz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AN3E-r0-3e1b7c2bb3d7ab5d.html)** · **[Save Format Map](Catz-Save-map)**

- **Full Release Title:** Catz (USA, Europe)
- **Game Code / Family:** `AN3E` / `AN3`
- **Release Key:** `AN3E-r0-3e1b7c2bb3d7ab5d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AN3E-r0-3e1b7c2bb3d7ab5d-boot.png) ![Loaded](screenshots/AN3E-r0-3e1b7c2bb3d7ab5d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Catz Save Map](Catz-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/catz/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3` · RLE (`0x30`): `250` · Compressed Pointer Tables: `23` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 292,520 B (285.7 KiB) (6.97%) | 525 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 107,140 B (104.6 KiB) (2.55%) | 1 |
| **Unknown** | 3,794,644 B (3.62 MiB) (90.47%) | 433 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 959 |
| **Coverage %** | **9.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 535 / 959 (55.79%) | — |

- **Top Identified Formats:** `compress.bios-rle` (256 · 244,600 B (238.9 KiB)) · `gfx.gba-palette` (267 · 47,424 B (46.3 KiB)) · `audio.m4a-song-table` (1 · 304 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001F86F0` | 1,712,136 B (1.63 MiB) | `2.736` bits/B | 0 |
| `0x00050424` | 329,332 B (321.6 KiB) | `7.386` bits/B | 0 |
| `0x000A0AB8` | 299,812 B (292.8 KiB) | `7.068` bits/B | 0 |
| `0x0039A718` | 88,272 B (86.2 KiB) | `2.899` bits/B | 0 |
| `0x003C5D40` | 76,280 B (74.5 KiB) | `3.231` bits/B | 0 |

- **Download Asset Map:** [`AN3E-r0-3e1b7c2bb3d7ab5d.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AN3E-r0-3e1b7c2bb3d7ab5d.asset-map.json.gz) (47,749 B (46.6 KiB))

```sh
gzip -dk AN3E-r0-3e1b7c2bb3d7ab5d.asset-map.json.gz && gbakit map verify rom.gba AN3E-r0-3e1b7c2bb3d7ab5d.asset-map.json
gbakit assets export rom.gba --asset-map AN3E-r0-3e1b7c2bb3d7ab5d.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `3` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `3` `≥200`) · `1` relative `u32` TOCs · `315` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00163c`, `0x0016a4`, `0x0016d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001a44`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
