# Sonic Pinball Party

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A86J-r0-cd45bf565840e4b3.html)** · **[Save Format Map](Sonic-Pinball-Party-A86J-Save-map)**

- **Full Release Title:** Sonic Pinball Party (Japan) (En,Ja,Fr,De,Es,It)
- **Game Code / Family:** `A86J` / `A86`
- **Release Key:** `A86J-r0-cd45bf565840e4b3`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A86J-r0-cd45bf565840e4b3-boot.png) ![Loaded](screenshots/A86J-r0-cd45bf565840e4b3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Sonic Pinball Party Save Map](Sonic-Pinball-Party-A86J-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a86j/sonic-pinball-party-a86j.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a86j/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `31` · **Caller Chains:** `5` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `295` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `FLASH512_V131`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,503,682 B (1.43 MiB) (17.93%) | 1,162 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 461,448 B (450.6 KiB) (5.50%) | 1 |
| **Unknown** | 6,423,478 B (6.13 MiB) (76.57%) | 977 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,140 |
| **Coverage %** | **23.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,236 / 2,140 (57.76%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (266 · 1,127,170 B (1.07 MiB)) · `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (893 · 112,576 B (109.9 KiB)) · `audio.m4a-song-table` (1 · 1,600 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001350F0` | 391,820 B (382.6 KiB) | `6.290` bits/B | 0 |
| `0x005738DB` | 292,353 B (285.5 KiB) | `1.750` bits/B | 0 |
| `0x0028C9E0` | 280,832 B (274.2 KiB) | `7.042` bits/B | 0 |
| `0x001BEF38` | 231,820 B (226.4 KiB) | `6.755` bits/B | 0 |
| `0x00694510` | 213,932 B (208.9 KiB) | `2.702` bits/B | 0 |

- **Download Asset Map:** [`A86J-r0-cd45bf565840e4b3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A86J-r0-cd45bf565840e4b3.asset-map.json.gz) (127,640 B (124.6 KiB))

```sh
gzip -dk A86J-r0-cd45bf565840e4b3.asset-map.json.gz && gbakit map verify rom.gba A86J-r0-cd45bf565840e4b3.asset-map.json
gbakit assets export rom.gba --asset-map A86J-r0-cd45bf565840e4b3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `9` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `45` ROM pointer tables (`≥32` entries, `6` `≥200`) · `3` relative `u32` TOCs · `276` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05c710`, `0x05c790`, `0x05c864` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05cb08`, `0x05ccec`, `0x05cd50`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05fed6`, `0x0e3e18`, `0x11579c`, `0x1443e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
