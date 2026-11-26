# Tron 2.0 - Killer App

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTNP-r0-486e444fbb8a030d.html)** · **[Save Format Map](Tron-2-0-Killer-App-Save-map)**

- **Full Release Title:** Tron 2.0 - Killer App (Europe)
- **Game Code / Family:** `BTNP` / `BTN`
- **Release Key:** `BTNP-r0-486e444fbb8a030d`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTNP-r0-486e444fbb8a030d-boot.png) ![Loaded](screenshots/BTNP-r0-486e444fbb8a030d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tron 2.0 - Killer App Save Map](Tron-2-0-Killer-App-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tron-2-0-killer-app/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BTNE` (`BTNE-r0-f6ff155faa1eb321`, header family `BTN`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,694,182 B (2.57 MiB) (16.06%) | 2,109 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 767,009 B (749.0 KiB) (4.57%) | 1 |
| **Unknown** | 13,316,025 B (12.70 MiB) (79.37%) | 1,717 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 3,827 |
| **Coverage %** | **20.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,139 / 3,827 (55.89%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,370 · 2,597,000 B (2.48 MiB)) · `gfx.gba-palette` (736 · 89,312 B (87.2 KiB)) · `audio.sonix-sample` (2 · 7,678 B (7.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00321220` | 912,864 B (891.5 KiB) | `4.427` bits/B | 0 |
| `0x0013AE24` | 778,552 B (760.3 KiB) | `7.817` bits/B | 0 |
| `0x00458064` | 715,932 B (699.2 KiB) | `5.076` bits/B | 0 |
| `0x00506D20` | 435,936 B (425.7 KiB) | `5.283` bits/B | 0 |
| `0x00227FF8` | 430,480 B (420.4 KiB) | `5.775` bits/B | 0 |

- **Download Asset Map:** [`BTNE-r0-f6ff155faa1eb321.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTNE-r0-f6ff155faa1eb321.asset-map.json.gz) (190,938 B (186.5 KiB))

```sh
gzip -dk BTNE-r0-f6ff155faa1eb321.asset-map.json.gz && gbakit map verify rom.gba BTNE-r0-f6ff155faa1eb321.asset-map.json
gbakit assets export rom.gba --asset-map BTNE-r0-f6ff155faa1eb321.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`11` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `2` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `0` `≥200`) · `4` relative `u32` TOCs · `266` OAM metasprite hits · FourCC archives: `MThd`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0151e0`, `0x0152dc`, `0x0153d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x015dcc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x136b14`, `0x1bbcb4`, `0x1bfbc8`, `0x1f2cea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
