# Tom Clancy's Splinter Cell - Pandora Tomorrow

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BSLP-r0-a658f95371c3e52d.html)** · **[Save Format Map](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow-Save-map)**

- **Full Release Title:** Tom Clancy's Splinter Cell - Pandora Tomorrow (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `BSLP` / `BSL`
- **Release Key:** `BSLP-r0-a658f95371c3e52d`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BSLP-r0-a658f95371c3e52d-boot.png) ![Loaded](screenshots/BSLP-r0-a658f95371c3e52d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tom Clancy's Splinter Cell - Pandora Tomorrow Save Map](Tom-Clancys-Splinter-Cell-Pandora-Tomorrow-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tom-clancys-splinter-cell-pandora-tomorrow/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BSLE` (`BSLE-r0-b5ebb6f404433057`, header family `BSL`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 83,664 B (81.7 KiB) (1.00%) | 1,606 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 12,032 B (11.8 KiB) (0.14%) | 1 |
| **Unknown** | 8,292,912 B (7.91 MiB) (98.86%) | 1,377 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,984 |
| **Coverage %** | **1.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,678 / 2,984 (56.23%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,604 · 80,608 B (78.7 KiB)) · `audio.m4a-song-table` (1 · 2,864 B (2.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000CD210` | 7,536,368 B (7.19 MiB) | `7.118` bits/B | 8 |
| `0x0009F4CC` | 184,852 B (180.5 KiB) | `5.826` bits/B | 0 |
| `0x00040858` | 63,396 B (61.9 KiB) | `6.628` bits/B | 0 |
| `0x00031B08` | 57,096 B (55.8 KiB) | `6.534` bits/B | 0 |
| `0x00022818` | 56,052 B (54.7 KiB) | `6.460` bits/B | 0 |

- **Download Asset Map:** [`BSLE-r0-b5ebb6f404433057.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BSLE-r0-b5ebb6f404433057.asset-map.json.gz) (180,340 B (176.1 KiB))

```sh
gzip -dk BSLE-r0-b5ebb6f404433057.asset-map.json.gz && gbakit map verify rom.gba BSLE-r0-b5ebb6f404433057.asset-map.json
gbakit assets export rom.gba --asset-map BSLE-r0-b5ebb6f404433057.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`3` ASCII strings · `27` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `11` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `4` `≥200`) · `30` relative `u32` TOCs · `247` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11a73e`, `0x1901de`, `0x1c7160`, `0x4a0e52`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
