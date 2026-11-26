# Madden NFL 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2ME-r0-0eb0316e9eaf3848.html)** · **[Save Format Map](Madden-NFL-2002-Save-map)**

- **Full Release Title:** Madden NFL 2002 (USA)
- **Game Code / Family:** `A2ME` / `A2M`
- **Release Key:** `A2ME-r0-0eb0316e9eaf3848`
- **Engine / SDK Community:** `comm-032`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2ME-r0-0eb0316e9eaf3848-boot.png) ![Loaded](screenshots/A2ME-r0-0eb0316e9eaf3848-loaded.png) ![Live VRAM Tiles](screenshots/A2ME-r0-0eb0316e9eaf3848-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2002 Save Map](Madden-NFL-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `414` non-zero tiles · `16` active palettes · VRAM ROM matches: `42/45` · PRAM ROM matches: `0/2`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 12,866 B (12.6 KiB) (0.31%) | 88 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 131,072 B (128.0 KiB) (3.12%) | 1 |
| **Unknown** | 4,050,366 B (3.86 MiB) (96.57%) | 87 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 176 |
| **Coverage %** | **3.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 88 / 176 (50.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (85 · 11,360 B (11.1 KiB)) · `compress.bios-huffman` (1 · 850 B) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0011D06C` | 929,724 B (907.9 KiB) | `0.316` bits/B | 0 |
| `0x00222A44` | 388,580 B (379.5 KiB) | `4.703` bits/B | 0 |
| `0x00336624` | 326,876 B (319.2 KiB) | `5.361` bits/B | 0 |
| `0x00399B98` | 287,848 B (281.1 KiB) | `4.682` bits/B | 0 |
| `0x00030246` | 262,074 B (255.9 KiB) | `5.922` bits/B | 0 |

- **Download Asset Map:** [`A2ME-r0-0eb0316e9eaf3848.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A2ME-r0-0eb0316e9eaf3848.asset-map.json.gz) (12,216 B (11.9 KiB))

```sh
gzip -dk A2ME-r0-0eb0316e9eaf3848.asset-map.json.gz && gbakit map verify rom.gba A2ME-r0-0eb0316e9eaf3848.asset-map.json
gbakit assets export rom.gba --asset-map A2ME-r0-0eb0316e9eaf3848.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `3` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `120` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x105db0`, `0x2d4fc8`, `0x38c48a`, `0x38e43e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
