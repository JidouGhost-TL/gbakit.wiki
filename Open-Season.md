# Open Season

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BOAE-r0-f534d904a99b61e9.html)** · **[Save Format Map](Open-Season-Save-map)**

- **Full Release Title:** Open Season (USA) (En,Fr,Es)
- **Game Code / Family:** `BOAE` / `BOA`
- **Release Key:** `BOAE-r0-f534d904a99b61e9`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806e9e8)
- **Button Sequence:** `A, B, L, R, UP, DOWN, LEFT, RIGHT, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000078` · **ROM Table Address:** `0x0806e9e8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BOAE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Open Season Save Map](Open-Season-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/open-season/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `39` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 88,483 B (86.4 KiB) (1.05%) | 637 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,134,460 B (1.08 MiB) (13.52%) | 1 |
| **Unknown** | 7,165,665 B (6.83 MiB) (85.42%) | 575 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,213 |
| **Coverage %** | **14.58%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 660 / 1,213 (54.41%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (5 · 52,147 B (50.9 KiB)) · `gfx.gba-palette` (630 · 33,600 B (32.8 KiB)) · `audio.m4a-song-table` (1 · 2,544 B (2.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00521120` | 952,720 B (930.4 KiB) | `6.616` bits/B | 0 |
| `0x00144734` | 728,976 B (711.9 KiB) | `7.135` bits/B | 0 |
| `0x0062E880` | 455,536 B (444.9 KiB) | `5.663` bits/B | 0 |
| `0x002880A0` | 440,432 B (430.1 KiB) | `6.040` bits/B | 0 |
| `0x00407848` | 405,696 B (396.2 KiB) | `6.934` bits/B | 0 |

- **Download Asset Map:** [`BOAE-r0-f534d904a99b61e9.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BOAE-r0-f534d904a99b61e9.asset-map.json.gz) (70,949 B (69.3 KiB))

```sh
gzip -dk BOAE-r0-f534d904a99b61e9.asset-map.json.gz && gbakit map verify rom.gba BOAE-r0-f534d904a99b61e9.asset-map.json
gbakit assets export rom.gba --asset-map BOAE-r0-f534d904a99b61e9.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`422` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `290` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a7738`, `0x0a84d0`, `0x116644`, `0x130856`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
