# Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A73J-r0-366a001eb6ec8273.html)** · **[Save Format Map](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai-Save-map)**

- **Full Release Title:** Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai (Japan)
- **Game Code / Family:** `A73J` / `A73`
- **Release Key:** `A73J-r0-366a001eb6ec8273`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A73J-r0-366a001eb6ec8273-boot.png) ![Loaded](screenshots/A73J-r0-366a001eb6ec8273-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Whistle! - Dai-37-kai Tokyo-to Chuugakkou Sougou Taiiku Soccer Taikai Save Map](Whistle-Dai-37-kai-Tokyo-to-Chuugakkou-Sougou-Taiiku-Soccer-Taikai-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/whistle-dai-37-kai-tokyo-to-chuugakkou-sougou-taiiku-soccer-taikai/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1705` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `SRAM_V113`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 3,759,308 B (3.59 MiB) (44.81%) | 2,446 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 44,592 B (43.5 KiB) (0.53%) | 1 |
| **Unknown** | 4,584,708 B (4.37 MiB) (54.65%) | 2,007 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,454 |
| **Coverage %** | **45.35%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,477 / 4,454 (55.61%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,593 · 3,562,332 B (3.40 MiB)) · `gfx.gba-palette` (851 · 195,712 B (191.1 KiB)) · `audio.m4a-song-table` (1 · 1,072 B (1.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007478A0` | 710,960 B (694.3 KiB) | `5.785` bits/B | 0 |
| `0x001C84EC` | 439,060 B (428.8 KiB) | `5.834` bits/B | 0 |
| `0x00233820` | 298,164 B (291.2 KiB) | `6.253` bits/B | 0 |
| `0x00120320` | 296,488 B (289.5 KiB) | `5.885` bits/B | 0 |
| `0x000AC870` | 212,112 B (207.1 KiB) | `7.326` bits/B | 0 |

- **Download Asset Map:** [`A73J-r0-366a001eb6ec8273.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A73J-r0-366a001eb6ec8273.asset-map.json.gz) (193,457 B (188.9 KiB))

```sh
gzip -dk A73J-r0-366a001eb6ec8273.asset-map.json.gz && gbakit map verify rom.gba A73J-r0-366a001eb6ec8273.asset-map.json
gbakit assets export rom.gba --asset-map A73J-r0-366a001eb6ec8273.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`5` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `20` · Huffman `0x13`: `7` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `237` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x073ce4`, `0x0ec862`, `0x14f0ba`, `0x16ad26`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
