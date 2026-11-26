# Hachiemon

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8EJ-r0-9462d7cfcd807b43.html)** · **[Save Format Map](Hachiemon-Save-map)**

- **Full Release Title:** Hachiemon (Japan)
- **Game Code / Family:** `A8EJ` / `A8E`
- **Release Key:** `A8EJ-r0-9462d7cfcd807b43`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A8EJ-r0-9462d7cfcd807b43-boot.png) ![Loaded](screenshots/A8EJ-r0-9462d7cfcd807b43-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hachiemon Save Map](Hachiemon-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hachiemon/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1086` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 889,659 B (868.8 KiB) (21.21%) | 1,786 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 358,953 B (350.5 KiB) (8.56%) | 1 |
| **Unknown** | 2,945,692 B (2.81 MiB) (70.23%) | 1,704 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,491 |
| **Coverage %** | **29.77%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,840 / 3,491 (52.71%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,185 · 815,547 B (796.4 KiB)) · `gfx.gba-palette` (600 · 73,920 B (72.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000BC040` | 349,652 B (341.5 KiB) | `5.473` bits/B | 0 |
| `0x0023BD38` | 196,924 B (192.3 KiB) | `7.160` bits/B | 0 |
| `0x0017ACDC` | 164,788 B (160.9 KiB) | `6.448` bits/B | 0 |
| `0x002176CC` | 149,068 B (145.6 KiB) | `7.374` bits/B | 0 |
| `0x00089100` | 139,648 B (136.4 KiB) | `5.622` bits/B | 0 |

- **Download Asset Map:** [`A8EJ-r0-9462d7cfcd807b43.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8EJ-r0-9462d7cfcd807b43.asset-map.json.gz) (172,359 B (168.3 KiB))

```sh
gzip -dk A8EJ-r0-9462d7cfcd807b43.asset-map.json.gz && gbakit map verify rom.gba A8EJ-r0-9462d7cfcd807b43.asset-map.json
gbakit assets export rom.gba --asset-map A8EJ-r0-9462d7cfcd807b43.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `4` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `71` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `154` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x088e70`, `0x19cb2c`, `0x207530`, `0x23ccd2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
