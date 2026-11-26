# Monster Truck Madness

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMTE-r0-0785bd8b0caf4560.html)** · **[Save Format Map](Monster-Truck-Madness-Save-map)**

- **Full Release Title:** Monster Truck Madness (USA, Europe)
- **Game Code / Family:** `BMTE` / `BMT`
- **Release Key:** `BMTE-r0-0785bd8b0caf4560`
- **Engine / SDK Community:** `comm-023`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMTE-r0-0785bd8b0caf4560-boot.png) ![Loaded](screenshots/BMTE-r0-0785bd8b0caf4560-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster Truck Madness Save Map](Monster-Truck-Madness-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-truck-madness/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,222,863 B (3.07 MiB) (76.84%) | 243 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 971,441 B (948.7 KiB) (23.16%) | 218 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 461 |
| **Coverage %** | **76.84%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 160 / 461 (34.71%) | — |

- **Top Identified Formats:** `studio.piff-rbhf` (97 · 2,865,812 B (2.73 MiB)) · `audio.gax-sample` (29 · 348,579 B (340.4 KiB)) · `gfx.gba-palette` (115 · 8,000 B (7.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0009E332` | 402,430 B (393.0 KiB) | `6.436` bits/B | 1 |
| `0x00100750` | 145,016 B (141.6 KiB) | `6.490` bits/B | 0 |
| `0x000000C0` | 60,400 B (59.0 KiB) | `6.705` bits/B | 1 |
| `0x00064C92` | 57,498 B (56.2 KiB) | `7.273` bits/B | 1 |
| `0x0001708C` | 36,564 B (35.7 KiB) | `6.733` bits/B | 0 |

- **Download Asset Map:** [`BMTE-r0-0785bd8b0caf4560.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMTE-r0-0785bd8b0caf4560.asset-map.json.gz) (27,699 B (27.0 KiB))

```sh
gzip -dk BMTE-r0-0785bd8b0caf4560.asset-map.json.gz && gbakit map verify rom.gba BMTE-r0-0785bd8b0caf4560.asset-map.json
gbakit assets export rom.gba --asset-map BMTE-r0-0785bd8b0caf4560.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `1` `≥200`) · `23` relative `u32` TOCs · `146` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x26d21c`, `0x39736e`, `0x3b119c`, `0x3b42ae`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
