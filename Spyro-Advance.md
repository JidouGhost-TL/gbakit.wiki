# Spyro Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4SJ-r0-8e0726f263a61b09.html)** · **[Save Format Map](Spyro-Advance-Save-map)**

- **Full Release Title:** Spyro Advance (Japan)
- **Game Code / Family:** `A4SJ` / `A4S`
- **Release Key:** `A4SJ-r0-8e0726f263a61b09`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A4SJ-r0-8e0726f263a61b09-boot.png) ![Loaded](screenshots/A4SJ-r0-8e0726f263a61b09-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro Advance Save Map](Spyro-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `279` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 941,947 B (919.9 KiB) (11.23%) | 1,212 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 62,424 B (61.0 KiB) (0.74%) | 1 |
| **Unknown** | 7,384,237 B (7.04 MiB) (88.03%) | 938 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,151 |
| **Coverage %** | **11.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,260 / 2,151 (58.58%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (242 · 819,902 B (800.7 KiB)) · `gfx.gba-palette` (967 · 92,384 B (90.2 KiB)) · `compress.bios-rle` (1 · 27,565 B (26.9 KiB)) · `audio.m4a-song-table` (1 · 1,904 B (1.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006808A4` | 531,088 B (518.6 KiB) | `5.252` bits/B | 0 |
| `0x00588458` | 359,848 B (351.4 KiB) | `2.137` bits/B | 0 |
| `0x00220C14` | 199,700 B (195.0 KiB) | `7.270` bits/B | 0 |
| `0x00620E40` | 196,800 B (192.2 KiB) | `5.247` bits/B | 0 |
| `0x00131D78` | 193,504 B (189.0 KiB) | `6.587` bits/B | 0 |

- **Download Asset Map:** [`A4SJ-r0-8e0726f263a61b09.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4SJ-r0-8e0726f263a61b09.asset-map.json.gz) (129,190 B (126.2 KiB))

```sh
gzip -dk A4SJ-r0-8e0726f263a61b09.asset-map.json.gz && gbakit map verify rom.gba A4SJ-r0-8e0726f263a61b09.asset-map.json
gbakit assets export rom.gba --asset-map A4SJ-r0-8e0726f263a61b09.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`23` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `402` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x115484`, `0x1a152a`, `0x238822`, `0x2488e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
