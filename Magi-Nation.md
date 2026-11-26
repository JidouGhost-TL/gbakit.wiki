# Magi Nation

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2IJ-r0-9b165be04a96d311.html)** · **[Save Format Map](Magi-Nation-Save-map)**

- **Full Release Title:** Magi Nation (Japan)
- **Game Code / Family:** `A2IJ` / `A2I`
- **Release Key:** `A2IJ-r0-9b165be04a96d311`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/A2IJ-r0-9b165be04a96d311-boot.png) ![Loaded](screenshots/A2IJ-r0-9b165be04a96d311-loaded.png) ![Live VRAM Tiles](screenshots/A2IJ-r0-9b165be04a96d311-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Magi Nation Save Map](Magi-Nation-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/magi-nation/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`
- **Live mGBA VRAM/PRAM Probe (600f):** `1500` non-zero tiles · `13` active palettes · VRAM ROM matches: `186/189` · PRAM ROM matches: `1/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 203,232 B (198.5 KiB) (2.42%) | 958 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 136,304 B (133.1 KiB) (1.62%) | 1 |
| **Unknown** | 8,049,072 B (7.68 MiB) (95.95%) | 837 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,796 |
| **Coverage %** | **4.05%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,016 / 1,796 (56.57%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (956 · 198,112 B (193.5 KiB)) · `audio.paragon5-sample` (1 · 4,928 B (4.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001ABBC4` | 6,294,036 B (6.00 MiB) | `5.858` bits/B | 0 |
| `0x007AD918` | 201,336 B (196.6 KiB) | `5.075` bits/B | 0 |
| `0x00025C8C` | 107,264 B (104.8 KiB) | `6.687` bits/B | 0 |
| `0x001324C8` | 88,996 B (86.9 KiB) | `3.565` bits/B | 0 |
| `0x000DCA08` | 84,560 B (82.6 KiB) | `5.301` bits/B | 0 |

- **Download Asset Map:** [`A2IJ-r0-9b165be04a96d311.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2IJ-r0-9b165be04a96d311.asset-map.json.gz) (102,691 B (100.3 KiB))

```sh
gzip -dk A2IJ-r0-9b165be04a96d311.asset-map.json.gz && gbakit map verify rom.gba A2IJ-r0-9b165be04a96d311.asset-map.json
gbakit assets export rom.gba --asset-map A2IJ-r0-9b165be04a96d311.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`2,608` ASCII strings · `15` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `12` · Huffman `0x13`: `5` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `22` ROM pointer tables (`≥32` entries, `8` `≥200`) · `59` relative `u32` TOCs · `622` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x052be8`, `0x6ce80c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
