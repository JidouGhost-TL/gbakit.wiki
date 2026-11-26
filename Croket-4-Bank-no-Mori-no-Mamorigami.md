# Croket! 4 - Bank no Mori no Mamorigami

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BK4J-r0-a0d3dab3b1cac3f1.html)** · **[Save Format Map](Croket-4-Bank-no-Mori-no-Mamorigami-Save-map)**

- **Full Release Title:** Croket! 4 - Bank no Mori no Mamorigami (Japan)
- **Game Code / Family:** `BK4J` / `BK4`
- **Release Key:** `BK4J-r0-a0d3dab3b1cac3f1`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BK4J-r0-a0d3dab3b1cac3f1-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Croket! 4 - Bank no Mori no Mamorigami Save Map](Croket-4-Bank-no-Mori-no-Mamorigami-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/croket-4-bank-no-mori-no-mamorigami/croket-4-bank-no-mori-no-mamorigami.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/croket-4-bank-no-mori-no-mamorigami/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `226` · RLE (`0x30`): `16` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 479,579 B (468.3 KiB) (2.86%) | 2,439 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,788,956 B (1.71 MiB) (10.66%) | 1 |
| **Unknown** | 14,508,681 B (13.84 MiB) (86.48%) | 2,123 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,563 |
| **Coverage %** | **13.52%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,518 / 4,563 (55.18%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,429 · 388,768 B (379.7 KiB)) · `compress.bios-lz77` (6 · 81,887 B (80.0 KiB)) · `audio.m4a-song-table` (1 · 5,808 B (5.7 KiB)) · `compress.bios-rle` (2 · 2,924 B (2.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x008518AC` | 6,265,656 B (5.98 MiB) | `7.141` bits/B | 8 |
| `0x0029B510` | 5,983,468 B (5.71 MiB) | `5.285` bits/B | 0 |
| `0x001C0814` | 86,780 B (84.7 KiB) | `3.196` bits/B | 0 |
| `0x0011499C` | 69,884 B (68.2 KiB) | `4.741` bits/B | 0 |
| `0x000A1630` | 63,192 B (61.7 KiB) | `6.678` bits/B | 0 |

- **Download Asset Map:** [`BK4J-r0-a0d3dab3b1cac3f1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BK4J-r0-a0d3dab3b1cac3f1.asset-map.json.gz) (261,992 B (255.9 KiB))

```sh
gzip -dk BK4J-r0-a0d3dab3b1cac3f1.asset-map.json.gz && gbakit map verify rom.gba BK4J-r0-a0d3dab3b1cac3f1.asset-map.json
gbakit assets export rom.gba --asset-map BK4J-r0-a0d3dab3b1cac3f1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`26` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `2` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `111` ROM pointer tables (`≥32` entries, `5` `≥200`) · `32` relative `u32` TOCs · `259` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Static Password Lookup Table (`static_password_table`)
- **Static Password Table(s):** `0x823948`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x06b3c4`, `0x06be60`, `0x06c438` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06cff0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b4d46`, `0x0b5128`, `0x0b7220`, `0x0bbfe0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
