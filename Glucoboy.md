# Glucoboy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJGE-r0-7b7a8085b4af16dc.html)** · **[Save Format Map](Glucoboy-Save-map)**

- **Full Release Title:** Glucoboy (Australia)
- **Game Code / Family:** `BJGE` / `BJG`
- **Release Key:** `BJGE-r0-7b7a8085b4af16dc`
- **Engine / SDK Community:** `comm-028`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BJGE-r0-7b7a8085b4af16dc-boot.png) ![Loaded](screenshots/BJGE-r0-7b7a8085b4af16dc-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Glucoboy Save Map](Glucoboy-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/glucoboy/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `16300` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 15,666,640 B (14.94 MiB) (93.38%) | 209 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,110,576 B (1.06 MiB) (6.62%) | 204 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 413 |
| **Coverage %** | **93.38%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 226 / 413 (54.72%) | — |

- **Top Identified Formats:** `audio.m4a-wavedata` (1 · 15,642,256 B (14.92 MiB)) · `gfx.gba-palette` (205 · 16,640 B (16.2 KiB)) · `audio.m4a-song-table` (1 · 7,424 B (7.2 KiB)) · `gba.rom-header` (1 · 192 B) · `compress.bios-rle` (1 · 128 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000F0F34` | 136,956 B (133.7 KiB) | `7.003` bits/B | 0 |
| `0x000B0E28` | 123,564 B (120.7 KiB) | `6.847` bits/B | 0 |
| `0x000891E4` | 98,400 B (96.1 KiB) | `6.545` bits/B | 0 |
| `0x000CF8E4` | 70,176 B (68.5 KiB) | `6.893` bits/B | 0 |
| `0x000E152C` | 59,860 B (58.5 KiB) | `7.477` bits/B | 0 |

- **Download Asset Map:** [`BJGE-r0-7b7a8085b4af16dc.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJGE-r0-7b7a8085b4af16dc.asset-map.json.gz) (28,082 B (27.4 KiB))

```sh
gzip -dk BJGE-r0-7b7a8085b4af16dc.asset-map.json.gz && gbakit map verify rom.gba BJGE-r0-7b7a8085b4af16dc.asset-map.json
gbakit assets export rom.gba --asset-map BJGE-r0-7b7a8085b4af16dc.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`7` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `9` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `4` `≥200`) · `212` relative `u32` TOCs · `381` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f79fc`, `0x25514c`, `0x26dd62`, `0x26dfc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
