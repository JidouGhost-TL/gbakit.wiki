# Jikkyou World Soccer Pocket 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJKJ-r0-5cfd354c5dcba758.html)** · **[Save Format Map](Jikkyou-World-Soccer-Pocket-2-Save-map)**

- **Full Release Title:** Jikkyou World Soccer Pocket 2 (Japan)
- **Game Code / Family:** `AJKJ` / `AJK`
- **Release Key:** `AJKJ-r0-5cfd354c5dcba758`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AJKJ-r0-5cfd354c5dcba758-boot.png) ![Loaded](screenshots/AJKJ-r0-5cfd354c5dcba758-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jikkyou World Soccer Pocket 2 Save Map](Jikkyou-World-Soccer-Pocket-2-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/jikkyou-world-soccer-pocket-2/jikkyou-world-soccer-pocket-2.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jikkyou-world-soccer-pocket-2/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `35` · RLE (`0x30`): `147` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,043,682 B (1019.2 KiB) (12.44%) | 1,925 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 88,488 B (86.4 KiB) (1.05%) | 1 |
| **Unknown** | 7,256,438 B (6.92 MiB) (86.50%) | 1,694 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,620 |
| **Coverage %** | **13.50%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,019 / 3,620 (55.77%) | — |

- **Top Identified Formats:** `compress.bios-rle` (147 · 612,340 B (598.0 KiB)) · `compress.bios-lz77` (35 · 310,606 B (303.3 KiB)) · `gfx.gba-palette` (1,742 · 120,544 B (117.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00566540` | 2,638,104 B (2.52 MiB) | `7.314` bits/B | 0 |
| `0x0018E728` | 211,180 B (206.2 KiB) | `2.078` bits/B | 0 |
| `0x002C2E40` | 198,580 B (193.9 KiB) | `1.909` bits/B | 0 |
| `0x005227F4` | 190,952 B (186.5 KiB) | `7.502` bits/B | 0 |
| `0x00271E58` | 139,000 B (135.7 KiB) | `2.036` bits/B | 0 |

- **Download Asset Map:** [`AJKJ-r0-5cfd354c5dcba758.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AJKJ-r0-5cfd354c5dcba758.asset-map.json.gz) (209,670 B (204.8 KiB))

```sh
gzip -dk AJKJ-r0-5cfd354c5dcba758.asset-map.json.gz && gbakit map verify rom.gba AJKJ-r0-5cfd354c5dcba758.asset-map.json
gbakit assets export rom.gba --asset-map AJKJ-r0-5cfd354c5dcba758.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`12` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `39` ROM pointer tables (`≥32` entries, `4` `≥200`) · `10` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000348`, `0x084864`, `0x0848a4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x086914`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3fed06`, `0x58b746`, `0x5dcebe`, `0x60ab06`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
