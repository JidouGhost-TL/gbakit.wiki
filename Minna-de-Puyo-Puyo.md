# Minna de Puyo Puyo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APYJ-r0-c6c5c6d73329d4af.html)** · **[Save Format Map](Minna-de-Puyo-Puyo-Save-map)**

- **Full Release Title:** Minna de Puyo Puyo (Japan) (En,Ja)
- **Game Code / Family:** `APYJ` / `APY`
- **Release Key:** `APYJ-r0-c6c5c6d73329d4af`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/APYJ-r0-c6c5c6d73329d4af-boot.png) ![Loaded](screenshots/APYJ-r0-c6c5c6d73329d4af-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Minna de Puyo Puyo Save Map](Minna-de-Puyo-Puyo-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/minna-de-puyo-puyo/minna-de-puyo-puyo.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-de-puyo-puyo/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `1` · **Python-Verified Checksums:** `3`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `APYE` (`APYE-r0-dedbf64eebeac72a`, header family `APY`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 176,140 B (172.0 KiB) (2.10%) | 577 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,872,816 B (1.79 MiB) (22.33%) | 1 |
| **Unknown** | 6,339,652 B (6.05 MiB) (75.57%) | 508 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,086 |
| **Coverage %** | **24.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 600 / 1,086 (55.25%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (574 · 158,528 B (154.8 KiB)) · `rom.multiboot` (1 · 10,236 B (10.0 KiB)) · `audio.m4a-song-table` (1 · 7,184 B (7.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D6278` | 2,577,944 B (2.46 MiB) | `6.984` bits/B | 0 |
| `0x0056B1A8` | 221,756 B (216.6 KiB) | `6.280` bits/B | 2 |
| `0x005BD1CC` | 159,496 B (155.8 KiB) | `6.464` bits/B | 0 |
| `0x005E42D4` | 140,976 B (137.7 KiB) | `6.154` bits/B | 0 |
| `0x00220044` | 123,860 B (121.0 KiB) | `6.084` bits/B | 0 |

- **Download Asset Map:** [`APYE-r0-dedbf64eebeac72a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APYE-r0-dedbf64eebeac72a.asset-map.json.gz) (60,466 B (59.0 KiB))

```sh
gzip -dk APYE-r0-dedbf64eebeac72a.asset-map.json.gz && gbakit map verify rom.gba APYE-r0-dedbf64eebeac72a.asset-map.json
gbakit assets export rom.gba --asset-map APYE-r0-dedbf64eebeac72a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`2` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `0` `≥200`) · `5` relative `u32` TOCs · `161` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x1d7ed8`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01a320`, `0x01a37c`, `0x01a748` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a43c`, `0x01a4a0`, `0x01a50c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0234a2`, `0x30658a`, `0x313c8e`, `0x342aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
