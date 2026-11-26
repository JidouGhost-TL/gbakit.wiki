# Dogz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B82E-r0-75a52a3b58b99789.html)** · **[Save Format Map](Dogz-Save-map)**

- **Full Release Title:** Dogz (USA)
- **Game Code / Family:** `B82E` / `B82`
- **Release Key:** `B82E-r0-75a52a3b58b99789`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0820024e)
- **Button Sequence:** `SELECT, START, RIGHT, LEFT, DOWN, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000B60` · **ROM Table Address:** `0x0820024e`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B82E
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dogz Save Map](Dogz-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dogz/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `319` · RLE (`0x30`): `8092` · Compressed Pointer Tables: `91` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,652,709 B (1.58 MiB) (19.70%) | 2,821 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 5,080 B (5.0 KiB) (0.06%) | 1 |
| **Unknown** | 6,730,819 B (6.42 MiB) (80.24%) | 2,178 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,000 |
| **Coverage %** | **19.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,945 / 5,000 (58.90%) | — |

- **Top Identified Formats:** `compress.bios-rle` (1,546 · 916,510 B (895.0 KiB)) · `compress.bios-lz77` (246 · 633,679 B (618.8 KiB)) · `gfx.gba-palette` (1,027 · 101,504 B (99.1 KiB)) · `audio.m4a-song-table` (1 · 824 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0048C596` | 3,614,354 B (3.45 MiB) | `6.028` bits/B | 0 |
| `0x000F66A0` | 898,660 B (877.6 KiB) | `6.868` bits/B | 0 |
| `0x00008550` | 189,076 B (184.6 KiB) | `6.139` bits/B | 0 |
| `0x00091C24` | 186,308 B (181.9 KiB) | `6.988` bits/B | 0 |
| `0x001D1D24` | 139,960 B (136.7 KiB) | `6.761` bits/B | 0 |

- **Download Asset Map:** [`B82E-r0-75a52a3b58b99789.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B82E-r0-75a52a3b58b99789.asset-map.json.gz) (229,891 B (224.5 KiB))

```sh
gzip -dk B82E-r0-75a52a3b58b99789.asset-map.json.gz && gbakit map verify rom.gba B82E-r0-75a52a3b58b99789.asset-map.json
gbakit assets export rom.gba --asset-map B82E-r0-75a52a3b58b99789.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`68` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `108` ROM pointer tables (`≥32` entries, `37` `≥200`) · `5` relative `u32` TOCs · `316` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001838`, `0x00189c`, `0x0018c8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001c3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1447b4`, `0x344cb4`, `0x63c862`, `0x66a43c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
