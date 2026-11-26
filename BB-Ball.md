# BB Ball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8LJ-r0-a0f2ec393d391ab7.html)** · **[Save Format Map](BB-Ball-Save-map)**

- **Full Release Title:** BB Ball (Japan)
- **Game Code / Family:** `A8LJ` / `A8L`
- **Release Key:** `A8LJ-r0-a0f2ec393d391ab7`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A8LJ-r0-a0f2ec393d391ab7-boot.png) ![Loaded](screenshots/A8LJ-r0-a0f2ec393d391ab7-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[BB Ball Save Map](BB-Ball-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bb-ball/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `174` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 102,628 B (100.2 KiB) (1.22%) | 299 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,446,960 B (1.38 MiB) (17.25%) | 1 |
| **Unknown** | 6,839,020 B (6.52 MiB) (81.53%) | 287 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 587 |
| **Coverage %** | **18.47%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 230 / 587 (39.18%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (1 · 47,566 B (46.5 KiB)) · `studio.is-asc03` (87 · 31,536 B (30.8 KiB)) · `gfx.gba-palette` (208 · 21,536 B (21.0 KiB)) · `compress.bios-lz77` (1 · 990 B) · `audio.m4a-song-table` (1 · 808 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004943E6` | 794,282 B (775.7 KiB) | `6.373` bits/B | 0 |
| `0x002E0020` | 351,972 B (343.7 KiB) | `6.351` bits/B | 0 |
| `0x0065BDC0` | 273,936 B (267.5 KiB) | `1.363` bits/B | 0 |
| `0x00360020` | 262,112 B (256.0 KiB) | `4.716` bits/B | 0 |
| `0x0013FD18` | 223,992 B (218.7 KiB) | `6.475` bits/B | 0 |

- **Download Asset Map:** [`A8LJ-r0-a0f2ec393d391ab7.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8LJ-r0-a0f2ec393d391ab7.asset-map.json.gz) (35,539 B (34.7 KiB))

```sh
gzip -dk A8LJ-r0-a0f2ec393d391ab7.asset-map.json.gz && gbakit map verify rom.gba A8LJ-r0-a0f2ec393d391ab7.asset-map.json
gbakit assets export rom.gba --asset-map A8LJ-r0-a0f2ec393d391ab7.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`22` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `6` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `1` `≥200`) · `496` relative `u32` TOCs · `460` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03afe8`, `0x03b17c`, `0x03b1d8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03b1d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0d4e7c`, `0x0d7504`, `0x0eb4c2`, `0x12b21e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
