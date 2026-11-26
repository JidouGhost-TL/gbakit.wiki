# Ninja Cop

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANXP-r0-19e05f6bd29aef78.html)** · **[Save Format Map](Ninja-Cop-Save-map)**

- **Full Release Title:** Ninja Cop (Europe)
- **Game Code / Family:** `ANXP` / `ANX`
- **Release Key:** `ANXP-r0-19e05f6bd29aef78`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ANXP-r0-19e05f6bd29aef78-boot.png) ![Loaded](screenshots/ANXP-r0-19e05f6bd29aef78-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ninja Cop Save Map](Ninja-Cop-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ninja-cop/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `ANXE` (`ANXE-r0-e5c18739cbe0f509`, header family `ANX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 867,036 B (846.7 KiB) (20.67%) | 2,071 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 275,236 B (268.8 KiB) (6.56%) | 1 |
| **Unknown** | 3,052,032 B (2.91 MiB) (72.77%) | 1,927 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 3,999 |
| **Coverage %** | **27.23%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,165 / 3,999 (54.14%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (595 · 732,862 B (715.7 KiB)) · `gfx.gba-palette` (1,473 · 126,336 B (123.4 KiB)) · `compress.bios-huffman` (1 · 4,038 B (3.9 KiB)) · `audio.m4a-song-table` (1 · 3,608 B (3.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0015AF50` | 432,096 B (422.0 KiB) | `2.322` bits/B | 0 |
| `0x0033ECBC` | 144,104 B (140.7 KiB) | `7.074` bits/B | 8 |
| `0x00014668` | 116,932 B (114.2 KiB) | `6.510` bits/B | 0 |
| `0x00368BC0` | 108,728 B (106.2 KiB) | `7.490` bits/B | 0 |
| `0x002A818C` | 101,968 B (99.6 KiB) | `4.344` bits/B | 0 |

- **Download Asset Map:** [`ANXE-r0-e5c18739cbe0f509.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ANXE-r0-e5c18739cbe0f509.asset-map.json.gz) (221,006 B (215.8 KiB))

```sh
gzip -dk ANXE-r0-e5c18739cbe0f509.asset-map.json.gz && gbakit map verify rom.gba ANXE-r0-e5c18739cbe0f509.asset-map.json
gbakit assets export rom.gba --asset-map ANXE-r0-e5c18739cbe0f509.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`1` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `18` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `16` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `118` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x35ed9c`, `0x38bb3e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
