# Rock 'N Roll Racing

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4RE-r0-e9ca59436c70e441.html)** · **[Save Format Map](Rock-N-Roll-Racing-Save-map)**

- **Full Release Title:** Rock 'N Roll Racing (USA)
- **Game Code / Family:** `A4RE` / `A4R`
- **Release Key:** `A4RE-r0-e9ca59436c70e441`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Rock 'N Roll Racing Save Map](Rock-N-Roll-Racing-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rock-n-roll-racing/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 57,856 B (56.5 KiB) (1.38%) | 243 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 99,370 B (97.0 KiB) (2.37%) | 1 |
| **Unknown** | 4,037,078 B (3.85 MiB) (96.25%) | 229 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 473 |
| **Coverage %** | **3.75%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 255 / 473 (53.91%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (242 · 57,664 B (56.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00169828` | 2,614,190 B (2.49 MiB) | `7.264` bits/B | 0 |
| `0x0014BD40` | 121,544 B (118.7 KiB) | `2.985` bits/B | 0 |
| `0x00130334` | 113,132 B (110.5 KiB) | `2.941` bits/B | 0 |
| `0x000E1130` | 95,064 B (92.8 KiB) | `5.666` bits/B | 0 |
| `0x000551DC` | 54,264 B (53.0 KiB) | `2.212` bits/B | 0 |

- **Download Asset Map:** [`A4RE-r0-e9ca59436c70e441.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A4RE-r0-e9ca59436c70e441.asset-map.json.gz) (29,514 B (28.8 KiB))

```sh
gzip -dk A4RE-r0-e9ca59436c70e441.asset-map.json.gz && gbakit map verify rom.gba A4RE-r0-e9ca59436c70e441.asset-map.json
gbakit assets export rom.gba --asset-map A4RE-r0-e9ca59436c70e441.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `188` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789!` @ `0x42b6c`
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001c68`, `0x001c94`, `0x001f2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001f24`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
