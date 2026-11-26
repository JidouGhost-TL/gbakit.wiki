# Tekken Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATKE-r0-09fc5ec1649ec162.html)** · **[Save Format Map](Tekken-Advance-Save-map)**

- **Full Release Title:** Tekken Advance (USA)
- **Game Code / Family:** `ATKE` / `ATK`
- **Release Key:** `ATKE-r0-09fc5ec1649ec162`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATKE-r0-09fc5ec1649ec162-boot.png) ![Loaded](screenshots/ATKE-r0-09fc5ec1649ec162-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tekken Advance Save Map](Tekken-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tekken-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 161,120 B (157.3 KiB) (1.92%) | 1,043 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 41,167 B (40.2 KiB) (0.49%) | 1 |
| **Unknown** | 8,186,321 B (7.81 MiB) (97.59%) | 995 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,039 |
| **Coverage %** | **2.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,061 / 2,039 (52.04%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,041 · 160,032 B (156.3 KiB)) · `audio.m4a-song-table` (1 · 896 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00494028` | 1,036,000 B (1011.7 KiB) | `7.226` bits/B | 0 |
| `0x00590F28` | 1,010,280 B (986.6 KiB) | `7.303` bits/B | 0 |
| `0x00343750` | 776,048 B (757.9 KiB) | `7.260` bits/B | 0 |
| `0x002B3E40` | 588,016 B (574.2 KiB) | `7.149` bits/B | 0 |
| `0x006879B0` | 495,080 B (483.5 KiB) | `7.258` bits/B | 0 |

- **Download Asset Map:** [`ATKE-r0-09fc5ec1649ec162.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATKE-r0-09fc5ec1649ec162.asset-map.json.gz) (119,479 B (116.7 KiB))

```sh
gzip -dk ATKE-r0-09fc5ec1649ec162.asset-map.json.gz && gbakit map verify rom.gba ATKE-r0-09fc5ec1649ec162.asset-map.json
gbakit assets export rom.gba --asset-map ATKE-r0-09fc5ec1649ec162.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`247` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `13` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `5` `≥200`) · `3` relative `u32` TOCs · `208` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00693c`, `0x0069fc`, `0x006b4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x006b78`, `0x006c78`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06f1f4`, `0x0d43d6`, `0x103ee2`, `0x1263d2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
