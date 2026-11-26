# Shaman King Card Game - Chou Senjiryakketsu 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AKAJ-r0-be5421eda8eac576.html)** · **[Save Format Map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map)**

- **Full Release Title:** Shaman King Card Game - Chou Senjiryakketsu 2 (Japan)
- **Game Code / Family:** `AKAJ` / `AKA`
- **Release Key:** `AKAJ-r0-be5421eda8eac576`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AKAJ-r0-be5421eda8eac576-boot.png) ![Loaded](screenshots/AKAJ-r0-be5421eda8eac576-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shaman King Card Game - Chou Senjiryakketsu 2 Save Map](Shaman-King-Card-Game-Chou-Senjiryakketsu-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-card-game-chou-senjiryakketsu-2/shaman-king-card-game-chou-senjiryakketsu-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-card-game-chou-senjiryakketsu-2/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `40` · **Caller Chains:** `7` · **Python-Verified Checksums:** `4`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `664` · RLE (`0x30`): `0` · Compressed Pointer Tables: `3` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,248,375 B (3.10 MiB) (38.72%) | 2,643 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 7,501 B (7.3 KiB) (0.09%) | 1 |
| **Unknown** | 5,132,732 B (4.89 MiB) (61.19%) | 2,409 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,053 |
| **Coverage %** | **38.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,825 / 5,053 (55.91%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (692 · 2,869,884 B (2.74 MiB)) · `gfx.gba-palette` (1,948 · 315,296 B (307.9 KiB)) · `compress.bios-rle` (1 · 61,723 B (60.3 KiB)) · `audio.m4a-song-table` (1 · 1,280 B (1.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0074186C` | 772,679 B (754.6 KiB) | `5.654` bits/B | 0 |
| `0x0009B78C` | 215,172 B (210.1 KiB) | `7.167` bits/B | 0 |
| `0x0070B898` | 176,604 B (172.5 KiB) | `2.333` bits/B | 0 |
| `0x002AB028` | 118,468 B (115.7 KiB) | `5.577` bits/B | 0 |
| `0x00274D64` | 117,540 B (114.8 KiB) | `1.802` bits/B | 0 |

- **Download Asset Map:** [`AKAJ-r0-be5421eda8eac576.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AKAJ-r0-be5421eda8eac576.asset-map.json.gz) (259,722 B (253.6 KiB))

```sh
gzip -dk AKAJ-r0-be5421eda8eac576.asset-map.json.gz && gbakit map verify rom.gba AKAJ-r0-be5421eda8eac576.asset-map.json
gbakit assets export rom.gba --asset-map AKAJ-r0-be5421eda8eac576.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`26` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `12` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `7` `≥200`) · `72` relative `u32` TOCs · `291` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001d88`, `0x001e0c`, `0x001e38` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0021a8`, `0x5c991c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x060d0a`, `0x060ff2`, `0x080f94`, `0x091b66`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
