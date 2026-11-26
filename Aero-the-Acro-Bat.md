# Aero the Acro-Bat

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAOE-r0-2d1631c5568a5890.html)** · **[Save Format Map](Aero-the-Acro-Bat-Save-map)**

- **Full Release Title:** Aero the Acro-Bat (USA)
- **Game Code / Family:** `AAOE` / `AAO`
- **Release Key:** `AAOE-r0-2d1631c5568a5890`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AAOE-r0-2d1631c5568a5890-boot.png) ![Loaded](screenshots/AAOE-r0-2d1631c5568a5890-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Aero the Acro-Bat Save Map](Aero-the-Acro-Bat-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/aero-the-acro-bat/aero-the-acro-bat.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/aero-the-acro-bat/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `2` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `159` · RLE (`0x30`): `11` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 219,725 B (214.6 KiB) (5.24%) | 165 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 719,788 B (702.9 KiB) (17.16%) | 1 |
| **Unknown** | 3,254,791 B (3.10 MiB) (77.60%) | 160 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 326 |
| **Coverage %** | **22.40%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 200 / 326 (61.35%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (4 · 182,733 B (178.5 KiB)) · `gfx.gba-palette` (160 · 36,800 B (35.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00091AFA` | 472,190 B (461.1 KiB) | `7.390` bits/B | 0 |
| `0x002CC227` | 196,001 B (191.4 KiB) | `1.511` bits/B | 0 |
| `0x00294028` | 146,878 B (143.4 KiB) | `1.446` bits/B | 8 |
| `0x002748E8` | 128,320 B (125.3 KiB) | `1.451` bits/B | 0 |
| `0x00132CB8` | 104,908 B (102.4 KiB) | `7.275` bits/B | 0 |

- **Download Asset Map:** [`AAOE-r0-2d1631c5568a5890.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAOE-r0-2d1631c5568a5890.asset-map.json.gz) (20,936 B (20.4 KiB))

```sh
gzip -dk AAOE-r0-2d1631c5568a5890.asset-map.json.gz && gbakit map verify rom.gba AAOE-r0-2d1631c5568a5890.asset-map.json
gbakit assets export rom.gba --asset-map AAOE-r0-2d1631c5568a5890.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`12` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `25` · LZ77 `0x11/12`: `424` · Huffman `0x13`: `16` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `8` ROM pointer tables (`≥32` entries, `2` `≥200`) · `91` relative `u32` TOCs · `120` OAM metasprite hits · FourCC archives: `GBAMOD2.`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfc28`, `0x0ec678`, `0x14b164`, `0x1c74e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
