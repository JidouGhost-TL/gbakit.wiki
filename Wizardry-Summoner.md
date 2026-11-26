# Wizardry Summoner

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWZJ-r0-73f6dba7fe8b4614.html)** · **[Save Format Map](Wizardry-Summoner-Save-map)**

- **Full Release Title:** Wizardry Summoner (Japan)
- **Game Code / Family:** `AWZJ` / `AWZ`
- **Release Key:** `AWZJ-r0-73f6dba7fe8b4614`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Wizardry Summoner Save Map](Wizardry-Summoner-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/wizardry-summoner/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AWZJ` (`AWZJ-r1-66329320537d0b1b`, header family `AWZ`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 152,472 B (148.9 KiB) (3.64%) | 616 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 437,732 B (427.5 KiB) (10.44%) | 1 |
| **Unknown** | 3,604,100 B (3.44 MiB) (85.93%) | 583 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,200 |
| **Coverage %** | **14.07%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 623 / 1,200 (51.92%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (613 · 116,096 B (113.4 KiB)) · `compress.bios-huffman` (1 · 35,656 B (34.8 KiB)) · `audio.m4a-song-table` (1 · 528 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000929B0` | 196,008 B (191.4 KiB) | `7.025` bits/B | 0 |
| `0x00310A30` | 165,080 B (161.2 KiB) | `7.118` bits/B | 0 |
| `0x002B9108` | 159,480 B (155.7 KiB) | `7.243` bits/B | 0 |
| `0x001F8F28` | 83,624 B (81.7 KiB) | `5.748` bits/B | 0 |
| `0x00360400` | 80,192 B (78.3 KiB) | `4.924` bits/B | 0 |

- **Download Asset Map:** [`AWZJ-r1-66329320537d0b1b.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWZJ-r1-66329320537d0b1b.asset-map.json.gz) (72,900 B (71.2 KiB))

```sh
gzip -dk AWZJ-r1-66329320537d0b1b.asset-map.json.gz && gbakit map verify rom.gba AWZJ-r1-66329320537d0b1b.asset-map.json
gbakit assets export rom.gba --asset-map AWZJ-r1-66329320537d0b1b.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `327` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03d214`, `0x03d290`, `0x03d2bc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03d634`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
