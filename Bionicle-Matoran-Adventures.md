# Bionicle - Matoran Adventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5AE-r0-a0df916402b36c0b.html)** · **[Save Format Map](Bionicle-Matoran-Adventures-Save-map)**

- **Full Release Title:** Bionicle - Matoran Adventures (USA, Europe) (En,Fr,De,Es,It,Nl,Sv,Da)
- **Game Code / Family:** `A5AE` / `A5A`
- **Release Key:** `A5AE-r0-a0df916402b36c0b`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A5AE-r0-a0df916402b36c0b-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bionicle - Matoran Adventures Save Map](Bionicle-Matoran-Adventures-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bionicle-matoran-adventures/bionicle-matoran-adventures.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bionicle-matoran-adventures/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `22` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio


## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 43,488 B (42.5 KiB) (1.04%) | 244 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 152,997 B (149.4 KiB) (3.65%) | 1 |
| **Unknown** | 3,997,819 B (3.81 MiB) (95.32%) | 216 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 461 |
| **Coverage %** | **4.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 284 / 461 (61.61%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (243 · 43,296 B (42.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00091538` | 390,868 B (381.7 KiB) | `6.907` bits/B | 0 |
| `0x00143B50` | 245,932 B (240.2 KiB) | `5.924` bits/B | 0 |
| `0x00061130` | 194,772 B (190.2 KiB) | `6.974` bits/B | 0 |
| `0x0031FAC4` | 149,464 B (146.0 KiB) | `6.396` bits/B | 1 |
| `0x00100020` | 140,944 B (137.6 KiB) | `6.529` bits/B | 0 |

- **Download Asset Map:** [`A5AE-r0-a0df916402b36c0b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5AE-r0-a0df916402b36c0b.asset-map.json.gz) (31,738 B (31.0 KiB))

```sh
gzip -dk A5AE-r0-a0df916402b36c0b.asset-map.json.gz && gbakit map verify rom.gba A5AE-r0-a0df916402b36c0b.asset-map.json
gbakit assets export rom.gba --asset-map A5AE-r0-a0df916402b36c0b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `4` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `437` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `enter passcode`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01ab50`, `0x208618`, `0x2b8fb0`, `0x2fcaae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
