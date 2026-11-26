# Madden NFL 2003

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANJE-r0-91e64ae7a24c2315.html)** · **[Save Format Map](Madden-NFL-2003-Save-map)**

- **Full Release Title:** Madden NFL 2003 (USA)
- **Game Code / Family:** `ANJE` / `ANJ`
- **Release Key:** `ANJE-r0-91e64ae7a24c2315`
- **Engine / SDK Community:** `comm-032`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/ANJE-r0-91e64ae7a24c2315-boot.png) ![Loaded](screenshots/ANJE-r0-91e64ae7a24c2315-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2003 Save Map](Madden-NFL-2003-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2003/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 144,696 B (141.3 KiB) (3.45%) | 82 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 65,536 B (64.0 KiB) (1.56%) | 1 |
| **Unknown** | 3,984,072 B (3.80 MiB) (94.99%) | 82 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 165 |
| **Coverage %** | **5.01%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 82 / 165 (49.70%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1 · 131,432 B (128.4 KiB)) · `gfx.gba-palette` (79 · 12,608 B (12.3 KiB)) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0005A978` | 607,544 B (593.3 KiB) | `6.393` bits/B | 0 |
| `0x002D4A64` | 399,964 B (390.6 KiB) | `4.886` bits/B | 0 |
| `0x001A048C` | 394,108 B (384.9 KiB) | `0.075` bits/B | 0 |
| `0x003388CC` | 318,004 B (310.6 KiB) | `5.305` bits/B | 0 |
| `0x003B0028` | 262,104 B (256.0 KiB) | `4.487` bits/B | 0 |

- **Download Asset Map:** [`ANJE-r0-91e64ae7a24c2315.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANJE-r0-91e64ae7a24c2315.asset-map.json.gz) (11,570 B (11.3 KiB))

```sh
gzip -dk ANJE-r0-91e64ae7a24c2315.asset-map.json.gz && gbakit map verify rom.gba ANJE-r0-91e64ae7a24c2315.asset-map.json
gbakit assets export rom.gba --asset-map ANJE-r0-91e64ae7a24c2315.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `13` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `124` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006a18`, `0x006a44`, `0x006c98` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002d0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01b6f6`, `0x167e7c`, `0x2d4fc8`, `0x38c440`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
