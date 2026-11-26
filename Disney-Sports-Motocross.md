# Disney Sports - Motocross

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AOME-r0-97a54acad2b7cec3.html)** · **[Save Format Map](Disney-Sports-Motocross-Save-map)**

- **Full Release Title:** Disney Sports - Motocross (USA)
- **Game Code / Family:** `AOME` / `AOM`
- **Release Key:** `AOME-r0-97a54acad2b7cec3`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AOME-r0-97a54acad2b7cec3-boot.png) ![Loaded](screenshots/AOME-r0-97a54acad2b7cec3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Sports - Motocross Save Map](Disney-Sports-Motocross-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-sports-motocross/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `17` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 589,775 B (576.0 KiB) (3.52%) | 912 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 121,312 B (118.5 KiB) (0.72%) | 1 |
| **Unknown** | 16,066,129 B (15.32 MiB) (95.76%) | 847 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,760 |
| **Coverage %** | **4.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 943 / 1,760 (53.58%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (5 · 298,791 B (291.8 KiB)) · `gfx.gba-palette` (882 · 184,704 B (180.4 KiB)) · `compress.bios-rle` (1 · 53,902 B (52.6 KiB)) · `compress.bios-lz77` (17 · 49,729 B (48.6 KiB)) · `compress.bios-huffman` (1 · 1,332 B (1.3 KiB)) · `studio.is-asc03` (5 · 1,125 B (1.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x009A30D4` | 724,736 B (707.8 KiB) | `1.831` bits/B | 1 |
| `0x008C0020` | 655,328 B (640.0 KiB) | `1.811` bits/B | 0 |
| `0x00466434` | 631,868 B (617.1 KiB) | `7.545` bits/B | 0 |
| `0x005888A8` | 622,884 B (608.3 KiB) | `7.154` bits/B | 0 |
| `0x00354934` | 571,108 B (557.7 KiB) | `7.408` bits/B | 0 |

- **Download Asset Map:** [`AOME-r0-97a54acad2b7cec3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AOME-r0-97a54acad2b7cec3.asset-map.json.gz) (113,633 B (111.0 KiB))

```sh
gzip -dk AOME-r0-97a54acad2b7cec3.asset-map.json.gz && gbakit map verify rom.gba AOME-r0-97a54acad2b7cec3.asset-map.json
gbakit assets export rom.gba --asset-map AOME-r0-97a54acad2b7cec3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`14` ASCII strings · `156` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `5` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `1` `≥200`) · `131` relative `u32` TOCs · `272` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x018e80`, `0x018eb0`, `0x019638` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0194f4`, `0x019e48`, `0x01a048`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x182c20`, `0x19888e`, `0x1aad22`, `0x21b9c8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
