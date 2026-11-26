# Pinball Challenge Deluxe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APLP-r0-459aa49b369e4f72.html)** · **[Save Format Map](Pinball-Challenge-Deluxe-Save-map)**

- **Full Release Title:** Pinball Challenge Deluxe (Europe)
- **Game Code / Family:** `APLP` / `APL`
- **Release Key:** `APLP-r0-459aa49b369e4f72`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/APLP-r0-459aa49b369e4f72-boot.png) ![Loaded](screenshots/APLP-r0-459aa49b369e4f72-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Pinball Challenge Deluxe Save Map](Pinball-Challenge-Deluxe-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/pinball-challenge-deluxe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,223,143 B (1.17 MiB) (29.16%) | 994 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 121,564 B (118.7 KiB) (2.90%) | 1 |
| **Unknown** | 2,849,597 B (2.72 MiB) (67.94%) | 939 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,934 |
| **Coverage %** | **32.06%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,000 / 1,934 (51.71%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (27 · 860,359 B (840.2 KiB)) · `gfx.gba-palette` (966 · 362,592 B (354.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002F5668` | 277,084 B (270.6 KiB) | `4.542` bits/B | 0 |
| `0x0000DFE9` | 239,443 B (233.8 KiB) | `0.530` bits/B | 0 |
| `0x002943F8` | 174,328 B (170.2 KiB) | `6.593` bits/B | 0 |
| `0x000750CC` | 149,580 B (146.1 KiB) | `7.283` bits/B | 0 |
| `0x0027201C` | 139,740 B (136.5 KiB) | `6.851` bits/B | 0 |

- **Download Asset Map:** [`APLP-r0-459aa49b369e4f72.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/APLP-r0-459aa49b369e4f72.asset-map.json.gz) (112,521 B (109.9 KiB))

```sh
gzip -dk APLP-r0-459aa49b369e4f72.asset-map.json.gz && gbakit map verify rom.gba APLP-r0-459aa49b369e4f72.asset-map.json
gbakit assets export rom.gba --asset-map APLP-r0-459aa49b369e4f72.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`4` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `15` · LZ77 `0x11/12`: `91` · Huffman `0x13`: `9` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `35` ROM pointer tables (`≥32` entries, `0` `≥200`) · `290` relative `u32` TOCs · `794` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x05bd08`, `0x13bbca`, `0x1c1d38`, `0x1c37e6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
