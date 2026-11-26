# Relaxuma na Mainichi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BR9J-r0-cf5237d713c60b9f.html)** · **[Save Format Map](Relaxuma-na-Mainichi-Save-map)**

- **Full Release Title:** Relaxuma na Mainichi (Japan)
- **Game Code / Family:** `BR9J` / `BR9`
- **Release Key:** `BR9J-r0-cf5237d713c60b9f`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BR9J-r0-cf5237d713c60b9f-boot.png) ![Loaded](screenshots/BR9J-r0-cf5237d713c60b9f-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Relaxuma na Mainichi Save Map](Relaxuma-na-Mainichi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/relaxuma-na-mainichi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `805` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 527,461 B (515.1 KiB) (12.58%) | 1,308 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,423,216 B (1.36 MiB) (33.93%) | 1 |
| **Unknown** | 2,243,627 B (2.14 MiB) (53.49%) | 697 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,006 |
| **Coverage %** | **46.51%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,322 / 2,006 (65.90%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,104 · 510,101 B (498.1 KiB)) · `gfx.gba-palette` (202 · 16,064 B (15.7 KiB)) · `audio.m4a-song-table` (1 · 1,104 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00190020` | 400,368 B (391.0 KiB) | `3.741` bits/B | 0 |
| `0x00037C24` | 297,440 B (290.5 KiB) | `7.510` bits/B | 8 |
| `0x00080624` | 253,580 B (247.6 KiB) | `7.278` bits/B | 0 |
| `0x000BE4D0` | 194,692 B (190.1 KiB) | `6.847` bits/B | 0 |
| `0x00128874` | 163,488 B (159.7 KiB) | `3.291` bits/B | 0 |

- **Download Asset Map:** [`BR9J-r0-cf5237d713c60b9f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BR9J-r0-cf5237d713c60b9f.asset-map.json.gz) (80,627 B (78.7 KiB))

```sh
gzip -dk BR9J-r0-cf5237d713c60b9f.asset-map.json.gz && gbakit map verify rom.gba BR9J-r0-cf5237d713c60b9f.asset-map.json
gbakit assets export rom.gba --asset-map BR9J-r0-cf5237d713c60b9f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `38` · LZ77 `0x11/12`: `30` · Huffman `0x13`: `3` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `178` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0024d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0984ce`, `0x0adebe`, `0x0d8f80`, `0x0dad36`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
