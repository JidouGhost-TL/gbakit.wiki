# Brother Bear

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBRE-r0-aebaac20a98b6ba8.html)** · **[Save Format Map](Brother-Bear-Save-map)**

- **Full Release Title:** Brother Bear (USA)
- **Game Code / Family:** `BBRE` / `BBR`
- **Release Key:** `BBRE-r0-aebaac20a98b6ba8`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BBRE-r0-aebaac20a98b6ba8-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Brother Bear Save Map](Brother-Bear-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/brother-bear/brother-bear.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/brother-bear/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `14` · **Caller Chains:** `5` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `133` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,477,513 B (1.41 MiB) (17.61%) | 952 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 102,196 B (99.8 KiB) (1.22%) | 1 |
| **Unknown** | 6,808,899 B (6.49 MiB) (81.17%) | 769 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,722 |
| **Coverage %** | **18.83%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,058 / 1,722 (61.44%) | — |

- **Top Identified Formats:** `audio.gax-sample` (54 · 783,751 B (765.4 KiB)) · `compress.bios-lz77` (26 · 439,889 B (429.6 KiB)) · `compress.bios-huffman` (2 · 95,874 B (93.6 KiB)) · `compress.bios-rle` (2 · 81,103 B (79.2 KiB)) · `gfx.gba-palette` (867 · 76,704 B (74.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00490968` | 3,499,876 B (3.34 MiB) | `7.466` bits/B | 0 |
| `0x002C0668` | 280,612 B (274.0 KiB) | `3.083` bits/B | 0 |
| `0x000C07F8` | 196,812 B (192.2 KiB) | `3.957` bits/B | 0 |
| `0x0014EAAC` | 190,784 B (186.3 KiB) | `3.006` bits/B | 0 |
| `0x00266324` | 170,972 B (167.0 KiB) | `3.512` bits/B | 0 |

- **Download Asset Map:** [`BBRE-r0-aebaac20a98b6ba8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBRE-r0-aebaac20a98b6ba8.asset-map.json.gz) (106,121 B (103.6 KiB))

```sh
gzip -dk BBRE-r0-aebaac20a98b6ba8.asset-map.json.gz && gbakit map verify rom.gba BBRE-r0-aebaac20a98b6ba8.asset-map.json
gbakit assets export rom.gba --asset-map BBRE-r0-aebaac20a98b6ba8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`43` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `3` `≥200`) · `197` relative `u32` TOCs · `267` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x0279d8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3f288a`, `0x44cb14`, `0x46de66`, `0x47426e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
