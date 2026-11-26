# Donkey Kong Country 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BDQE-r0-eef5120a58feaf19.html)** · **[Save Format Map](Donkey-Kong-Country-3-Save-map)**

- **Full Release Title:** Donkey Kong Country 3 (USA)
- **Game Code / Family:** `BDQE` / `BDQ`
- **Release Key:** `BDQE-r0-eef5120a58feaf19`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Donkey Kong Country 3 Save Map](Donkey-Kong-Country-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `862` · RLE (`0x30`): `783` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 317,691 B (310.2 KiB) (1.89%) | 1,201 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 256 B (0.00%) | 1 |
| **Unknown** | 16,459,269 B (15.70 MiB) (98.10%) | 1,158 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,360 |
| **Coverage %** | **1.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,234 / 2,360 (52.29%) | — |

- **Top Identified Formats:** `audio.rare-sample` (19 · 161,006 B (157.2 KiB)) · `gfx.gba-palette` (1,175 · 119,680 B (116.9 KiB)) · `compress.bios-huffman` (2 · 35,464 B (34.6 KiB)) · `compress.bios-lz77` (3 · 1,109 B (1.1 KiB)) · `compress.bios-rle` (1 · 240 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004007F0` | 1,058,480 B (1.01 MiB) | `7.420` bits/B | 0 |
| `0x00BFFCA8` | 895,012 B (874.0 KiB) | `6.821` bits/B | 0 |
| `0x00B2DFE0` | 859,304 B (839.2 KiB) | `6.368` bits/B | 0 |
| `0x0077ACA0` | 571,848 B (558.4 KiB) | `7.238` bits/B | 0 |
| `0x003778FC` | 560,852 B (547.7 KiB) | `7.819` bits/B | 0 |

- **Download Asset Map:** [`BDQE-r0-eef5120a58feaf19.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BDQE-r0-eef5120a58feaf19.asset-map.json.gz) (137,661 B (134.4 KiB))

```sh
gzip -dk BDQE-r0-eef5120a58feaf19.asset-map.json.gz && gbakit map verify rom.gba BDQE-r0-eef5120a58feaf19.asset-map.json
gbakit assets export rom.gba --asset-map BDQE-r0-eef5120a58feaf19.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`183` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `4` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `78` ROM pointer tables (`≥32` entries, `6` `≥200`) · `32` relative `u32` TOCs · `135` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e80dc`, `0x0eadf0`, `0x1ef430`, `0x1f4dc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
