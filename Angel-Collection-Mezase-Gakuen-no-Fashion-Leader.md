# Angel Collection - Mezase! Gakuen no Fashion Leader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFNJ-r0-6361765826b78e83.html)** · **[Save Format Map](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader-Save-map)**

- **Full Release Title:** Angel Collection - Mezase! Gakuen no Fashion Leader (Japan)
- **Game Code / Family:** `AFNJ` / `AFN`
- **Release Key:** `AFNJ-r0-6361765826b78e83`
- **Engine / SDK Community:** `comm-018`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AFNJ-r0-6361765826b78e83-boot.png) ![Loaded](screenshots/AFNJ-r0-6361765826b78e83-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Angel Collection - Mezase! Gakuen no Fashion Leader Save Map](Angel-Collection-Mezase-Gakuen-no-Fashion-Leader-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/angel-collection-mezase-gakuen-no-fashion-leader/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2741` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 49,017 B (47.9 KiB) (0.58%) | 654 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 2,897,804 B (2.76 MiB) (34.54%) | 1 |
| **Unknown** | 5,441,787 B (5.19 MiB) (64.87%) | 643 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,298 |
| **Coverage %** | **35.13%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 682 / 1,298 (52.54%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (649 · 25,088 B (24.5 KiB)) · `compress.bios-huffman` (1 · 13,230 B (12.9 KiB)) · `compress.bios-lz77` (2 · 10,123 B (9.9 KiB)) · `audio.m4a-song-table` (1 · 384 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004D4660` | 218,016 B (212.9 KiB) | `6.680` bits/B | 0 |
| `0x00509A20` | 208,468 B (203.6 KiB) | `7.109` bits/B | 0 |
| `0x0008C01C` | 200,284 B (195.6 KiB) | `6.986` bits/B | 0 |
| `0x00124CE4` | 160,832 B (157.1 KiB) | `5.197` bits/B | 0 |
| `0x001C0820` | 130,784 B (127.7 KiB) | `7.359` bits/B | 0 |

- **Download Asset Map:** [`AFNJ-r0-6361765826b78e83.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AFNJ-r0-6361765826b78e83.asset-map.json.gz) (78,023 B (76.2 KiB))

```sh
gzip -dk AFNJ-r0-6361765826b78e83.asset-map.json.gz && gbakit map verify rom.gba AFNJ-r0-6361765826b78e83.asset-map.json
gbakit assets export rom.gba --asset-map AFNJ-r0-6361765826b78e83.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`200` Shift-JIS runs · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `34` · Huffman `0x13`: `7` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `44` relative `u32` TOCs · `171` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00ac74`, `0x00acf4`, `0x00ad20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00b080`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10e012`, `0x10e40c`, `0x1fc9fe`, `0x1fcef6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
