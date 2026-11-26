# Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BPBJ-r0-f4bf6c111e9b4a6c.html)** · **[Save Format Map](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun-Save-map)**

- **Full Release Title:** Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun (Japan)
- **Game Code / Family:** `BPBJ` / `BPB`
- **Release Key:** `BPBJ-r0-f4bf6c111e9b4a6c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BPBJ-r0-f4bf6c111e9b4a6c-boot.png) ![Loaded](screenshots/BPBJ-r0-f4bf6c111e9b4a6c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pyuu to Fuku! Jaguar - Byoo to Deru! Megane-kun Save Map](Pyuu-to-Fuku-Jaguar-Byoo-to-Deru-Megane-kun-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pyuu-to-fuku-jaguar-byoo-to-deru-megane-kun/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1797` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_V113`, `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 654,799 B (639.5 KiB) (7.81%) | 1,670 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 480,256 B (469.0 KiB) (5.73%) | 1 |
| **Unknown** | 7,253,553 B (6.92 MiB) (86.47%) | 1,348 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,019 |
| **Coverage %** | **13.53%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,801 / 3,019 (59.66%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,015 · 552,495 B (539.5 KiB)) · `gfx.gba-palette` (653 · 99,616 B (97.3 KiB)) · `audio.m4a-song-table` (1 · 2,496 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004A4A28` | 417,320 B (407.5 KiB) | `5.181` bits/B | 0 |
| `0x005E2300` | 386,660 B (377.6 KiB) | `4.406` bits/B | 0 |
| `0x0050A870` | 325,280 B (317.7 KiB) | `4.183` bits/B | 0 |
| `0x006D04CC` | 195,380 B (190.8 KiB) | `5.942` bits/B | 0 |
| `0x006A5DBC` | 172,612 B (168.6 KiB) | `5.981` bits/B | 0 |

- **Download Asset Map:** [`BPBJ-r0-f4bf6c111e9b4a6c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BPBJ-r0-f4bf6c111e9b4a6c.asset-map.json.gz) (175,970 B (171.8 KiB))

```sh
gzip -dk BPBJ-r0-f4bf6c111e9b4a6c.asset-map.json.gz && gbakit map verify rom.gba BPBJ-r0-f4bf6c111e9b4a6c.asset-map.json
gbakit assets export rom.gba --asset-map BPBJ-r0-f4bf6c111e9b4a6c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`9` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `29` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `14` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `0` `≥200`) · `7` relative `u32` TOCs · `311` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07b032`, `0x0881ae`, `0x0be256`, `0x10f4e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
