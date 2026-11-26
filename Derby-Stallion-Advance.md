# Derby Stallion Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8PJ-r0-7c9d6f6db5b655b2.html)** · **[Save Format Map](Derby-Stallion-Advance-Save-map)**

- **Full Release Title:** Derby Stallion Advance (Japan)
- **Game Code / Family:** `A8PJ` / `A8P`
- **Release Key:** `A8PJ-r0-7c9d6f6db5b655b2`
- **Engine / SDK Community:** `comm-063`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A8PJ-r0-7c9d6f6db5b655b2-boot.png) ![Live VRAM Tiles](screenshots/A8PJ-r0-7c9d6f6db5b655b2-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Derby Stallion Advance Save Map](Derby-Stallion-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/derby-stallion-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1545` · RLE (`0x30`): `0` · Compressed Pointer Tables: `14` · SDK Save Tags: `FLASH_V126`
- **Live mGBA VRAM/PRAM Probe (600f):** `842` non-zero tiles · `24` active palettes · VRAM ROM matches: `0/105` · PRAM ROM matches: `0/4`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 773,978 B (755.8 KiB) (18.45%) | 1,505 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 10,952 B (10.7 KiB) (0.26%) | 1 |
| **Unknown** | 3,409,374 B (3.25 MiB) (81.29%) | 1,158 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,664 |
| **Coverage %** | **18.71%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,641 / 2,664 (61.60%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (525 · 694,514 B (678.2 KiB)) · `gfx.gba-palette` (978 · 78,816 B (77.0 KiB)) · `audio.m4a-song-table` (1 · 456 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00218000` | 480,948 B (469.7 KiB) | `5.844` bits/B | 0 |
| `0x003A21B4` | 255,572 B (249.6 KiB) | `7.204` bits/B | 0 |
| `0x00352E88` | 249,984 B (244.1 KiB) | `7.254` bits/B | 8 |
| `0x00290050` | 206,536 B (201.7 KiB) | `7.360` bits/B | 0 |
| `0x0031F8A4` | 190,760 B (186.3 KiB) | `5.729` bits/B | 0 |

- **Download Asset Map:** [`A8PJ-r0-7c9d6f6db5b655b2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A8PJ-r0-7c9d6f6db5b655b2.asset-map.json.gz) (155,969 B (152.3 KiB))

```sh
gzip -dk A8PJ-r0-7c9d6f6db5b655b2.asset-map.json.gz && gbakit map verify rom.gba A8PJ-r0-7c9d6f6db5b655b2.asset-map.json
gbakit assets export rom.gba --asset-map A8PJ-r0-7c9d6f6db5b655b2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`18` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `81` · LZ77 `0x11/12`: `41` · Huffman `0x13`: `21` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `4` `≥200`) · `71` relative `u32` TOCs · `358` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x012cb4`, `0x012d3c`, `0x012d68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0130ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07eb28`, `0x07ee80`, `0x09112e`, `0x0f194e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
