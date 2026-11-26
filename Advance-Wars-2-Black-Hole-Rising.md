# Advance Wars 2 - Black Hole Rising

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AW2E-r0-ef3cc89273f9df88.html)** · **[Save Format Map](Advance-Wars-2-Black-Hole-Rising-Save-map)**

- **Full Release Title:** Advance Wars 2 - Black Hole Rising (USA)
- **Game Code / Family:** `AW2E` / `AW2`
- **Release Key:** `AW2E-r0-ef3cc89273f9df88`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Advance Wars 2 - Black Hole Rising Save Map](Advance-Wars-2-Black-Hole-Rising-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/advance-wars-2-black-hole-rising/advance-wars-2-black-hole-rising.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/advance-wars-2-black-hole-rising/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `19` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,067,252 B (1.97 MiB) (24.64%) | 2,333 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,999,132 B (1.91 MiB) (23.83%) | 1 |
| **Unknown** | 4,322,224 B (4.12 MiB) (51.52%) | 1,935 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,269 |
| **Coverage %** | **48.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,411 / 4,269 (56.48%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (990 · 1,740,554 B (1.66 MiB)) · `gfx.gba-palette` (1,313 · 196,576 B (192.0 KiB)) · `compress.bios-rle` (25 · 84,390 B (82.4 KiB)) · `rom.multiboot` (3 · 41,500 B (40.5 KiB)) · `audio.m4a-song-table` (1 · 4,040 B (3.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0033FAF8` | 325,620 B (318.0 KiB) | `7.151` bits/B | 0 |
| `0x003AEF48` | 300,780 B (293.7 KiB) | `6.794` bits/B | 0 |
| `0x0058D0D0` | 215,600 B (210.5 KiB) | `6.803` bits/B | 1 |
| `0x00313858` | 180,864 B (176.6 KiB) | `7.262` bits/B | 0 |
| `0x005F29C4` | 152,864 B (149.3 KiB) | `5.488` bits/B | 0 |

- **Download Asset Map:** [`AW2E-r0-ef3cc89273f9df88.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AW2E-r0-ef3cc89273f9df88.asset-map.json.gz) (221,527 B (216.3 KiB))

```sh
gzip -dk AW2E-r0-ef3cc89273f9df88.asset-map.json.gz && gbakit map verify rom.gba AW2E-r0-ef3cc89273f9df88.asset-map.json
gbakit assets export rom.gba --asset-map AW2E-r0-ef3cc89273f9df88.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`5,777` ASCII strings · `28` Shift-JIS runs · `4` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `32` · LZ77 `0x11/12`: `25` · Huffman `0x13`: `9` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `40` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `136` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02eae4`, `0x02eb98`, `0x02ebf4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ee4c`, `0x063104`, `0x063168`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x08aac6`, `0x0a8efc`, `0x1b2efa`, `0x3052a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
