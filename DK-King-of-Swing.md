# DK - King of Swing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBKP-r0-e19a05e73a548d7c.html)** · **[Save Format Map](DK-King-of-Swing-Save-map)**

- **Full Release Title:** DK - King of Swing (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BBKP` / `BBK`
- **Release Key:** `BBKP-r0-e19a05e73a548d7c`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/BBKP-r0-e19a05e73a548d7c-boot.png) ![Loaded](screenshots/BBKP-r0-e19a05e73a548d7c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[DK - King of Swing Save Map](DK-King-of-Swing-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dk-king-of-swing/dk-king-of-swing.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dk-king-of-swing/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BBKE` (`BBKE-r0-f24ee049e02652e4`, header family `BBK`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 403,832 B (394.4 KiB) (4.81%) | 823 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 320,268 B (312.8 KiB) (3.82%) | 1 |
| **Unknown** | 7,664,508 B (7.31 MiB) (91.37%) | 725 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,549 |
| **Coverage %** | **8.63%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 878 / 1,549 (56.68%) | — |

- **Top Identified Formats:** `rom.multiboot` (2 · 261,360 B (255.2 KiB)) · `gfx.gba-palette` (819 · 140,928 B (137.6 KiB)) · `audio.m4a-song-table` (1 · 1,352 B (1.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B5074` | 511,408 B (499.4 KiB) | `5.425` bits/B | 0 |
| `0x00491DAC` | 344,632 B (336.6 KiB) | `0.931` bits/B | 0 |
| `0x000DA020` | 229,604 B (224.2 KiB) | `4.351` bits/B | 0 |
| `0x00410860` | 225,320 B (220.0 KiB) | `5.092` bits/B | 0 |
| `0x0077C39C` | 219,480 B (214.3 KiB) | `7.345` bits/B | 0 |

- **Download Asset Map:** [`BBKE-r0-f24ee049e02652e4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBKE-r0-f24ee049e02652e4.asset-map.json.gz) (87,158 B (85.1 KiB))

```sh
gzip -dk BBKE-r0-f24ee049e02652e4.asset-map.json.gz && gbakit map verify rom.gba BBKE-r0-f24ee049e02652e4.asset-map.json
gbakit assets export rom.gba --asset-map BBKE-r0-f24ee049e02652e4.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`319` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `11` `≥200`) · `31` relative `u32` TOCs · `427` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter a password`, `password`, `wrong password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x71eedc`, `0x8866fc`, `0x8867ac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x885114`, `0x8867b0`, `0x8868cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x9fe7f6`, `0xa1eacc`, `0xa4f116`, `0xa7fb10`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
