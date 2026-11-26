# Legend of Spyro, The - The Eternal Night

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BU7P-r0-85dbd52c64339fa2.html)** · **[Save Format Map](Legend-of-Spyro-The-The-Eternal-Night-Save-map)**

- **Full Release Title:** Legend of Spyro, The - The Eternal Night (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BU7P` / `BU7`
- **Release Key:** `BU7P-r0-85dbd52c64339fa2`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BU7P-r0-85dbd52c64339fa2-boot.png) ![Loaded](screenshots/BU7P-r0-85dbd52c64339fa2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Spyro, The - The Eternal Night Save Map](Legend-of-Spyro-The-The-Eternal-Night-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/legend-of-spyro-the-the-eternal-night/legend-of-spyro-the-the-eternal-night.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-spyro-the-the-eternal-night/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `15` · **Caller Chains:** `6` · **Python-Verified Checksums:** `2`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BU7E` (`BU7E-r0-faf9087020176b7f`, header family `BU7`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 9,441,705 B (9.00 MiB) (28.14%) | 2,237 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 252 B (0.00%) | 1 |
| **Unknown** | 24,112,475 B (23.00 MiB) (71.86%) | 2,154 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 4,392 |
| **Coverage %** | **28.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,309 / 4,392 (52.57%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (511 · 9,084,659 B (8.66 MiB)) · `gfx.gba-palette` (1,710 · 335,520 B (327.7 KiB)) · `compress.bios-huffman` (1 · 13,858 B (13.5 KiB)) · `compress.bios-rle` (9 · 7,273 B (7.1 KiB)) · `compress.bios-lz77` (5 · 203 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x01F5D46C` | 666,264 B (650.6 KiB) | `0.120` bits/B | 0 |
| `0x005C5408` | 487,428 B (476.0 KiB) | `4.234` bits/B | 0 |
| `0x01152510` | 353,108 B (344.8 KiB) | `7.904` bits/B | 0 |
| `0x00576360` | 323,240 B (315.7 KiB) | `3.373` bits/B | 0 |
| `0x0048F020` | 319,460 B (312.0 KiB) | `4.839` bits/B | 0 |

- **Download Asset Map:** [`BU7E-r0-faf9087020176b7f.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BU7E-r0-faf9087020176b7f.asset-map.json.gz) (263,927 B (257.7 KiB))

```sh
gzip -dk BU7E-r0-faf9087020176b7f.asset-map.json.gz && gbakit map verify rom.gba BU7E-r0-faf9087020176b7f.asset-map.json
gbakit assets export rom.gba --asset-map BU7E-r0-faf9087020176b7f.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`48` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `120` ROM pointer tables (`≥32` entries, `3` `≥200`) · `999` relative `u32` TOCs · `254` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x78b2f6` · `0x78bc5b`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x45f1e0`, `0x1084aae`, `0x109de66`, `0x109f37a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
