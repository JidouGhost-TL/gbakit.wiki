# Donkey Kong Country

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5NE-r0-3d624dba4b99aca2.html)** · **[Save Format Map](Donkey-Kong-Country-Save-map)**

- **Full Release Title:** Donkey Kong Country (USA)
- **Game Code / Family:** `A5NE` / `A5N`
- **Release Key:** `A5NE-r0-3d624dba4b99aca2`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A5NE-r0-3d624dba4b99aca2-boot.png) ![Loaded](screenshots/A5NE-r0-3d624dba4b99aca2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Donkey Kong Country Save Map](Donkey-Kong-Country-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/donkey-kong-country/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `500` · RLE (`0x30`): `461` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 119,919 B (117.1 KiB) (1.43%) | 793 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 8,268,689 B (7.89 MiB) (98.57%) | 753 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,546 |
| **Coverage %** | **1.43%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 804 / 1,546 (52.01%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (787 · 77,984 B (76.2 KiB)) · `audio.rare-sample` (4 · 40,904 B (39.9 KiB)) · `compress.bios-rle` (1 · 839 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006885F8` | 923,144 B (901.5 KiB) | `6.428` bits/B | 0 |
| `0x003A04E8` | 633,376 B (618.5 KiB) | `7.655` bits/B | 0 |
| `0x0059363C` | 444,868 B (434.4 KiB) | `6.558` bits/B | 0 |
| `0x00338154` | 426,104 B (416.1 KiB) | `7.450` bits/B | 0 |
| `0x00490C88` | 330,112 B (322.4 KiB) | `7.324` bits/B | 0 |

- **Download Asset Map:** [`A5NE-r0-3d624dba4b99aca2.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5NE-r0-3d624dba4b99aca2.asset-map.json.gz) (96,028 B (93.8 KiB))

```sh
gzip -dk A5NE-r0-3d624dba4b99aca2.asset-map.json.gz && gbakit map verify rom.gba A5NE-r0-3d624dba4b99aca2.asset-map.json
gbakit assets export rom.gba --asset-map A5NE-r0-3d624dba4b99aca2.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`709` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `4` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `2` `≥200`) · `39` relative `u32` TOCs · `231` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02bfc0`, `0x02c1c0`, `0x02c250` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x031190`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x132e82`, `0x1c86fc`, `0x2a2d00`, `0x2bec90`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
