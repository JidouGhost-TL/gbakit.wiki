# Lady Sia

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALDE-r0-e5621eacc61af62e.html)** · **[Save Format Map](Lady-Sia-Save-map)**

- **Full Release Title:** Lady Sia (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ALDE` / `ALD`
- **Release Key:** `ALDE-r0-e5621eacc61af62e`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lady Sia Save Map](Lady-Sia-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lady-sia/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 429,476 B (419.4 KiB) (10.24%) | 279 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 43,616 B (42.6 KiB) (1.04%) | 1 |
| **Unknown** | 3,721,212 B (3.55 MiB) (88.72%) | 275 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 555 |
| **Coverage %** | **11.28%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 237 / 555 (42.70%) | — |

- **Top Identified Formats:** `audio.konami-sample` (79 · 414,756 B (405.0 KiB)) · `gfx.gba-palette` (199 · 14,528 B (14.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0025A2FC` | 1,015,020 B (991.2 KiB) | `7.996` bits/B | 0 |
| `0x002158E4` | 277,524 B (271.0 KiB) | `6.153` bits/B | 0 |
| `0x001C3410` | 224,556 B (219.3 KiB) | `7.081` bits/B | 0 |
| `0x00130FC8` | 213,640 B (208.6 KiB) | `7.325` bits/B | 0 |
| `0x000021A8` | 188,760 B (184.3 KiB) | `6.479` bits/B | 0 |

- **Download Asset Map:** [`ALDE-r0-e5621eacc61af62e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALDE-r0-e5621eacc61af62e.asset-map.json.gz) (36,404 B (35.6 KiB))

```sh
gzip -dk ALDE-r0-e5621eacc61af62e.asset-map.json.gz && gbakit map verify rom.gba ALDE-r0-e5621eacc61af62e.asset-map.json
gbakit assets export rom.gba --asset-map ALDE-r0-e5621eacc61af62e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,299` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `35` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `10` ROM pointer tables (`≥32` entries, `0` `≥200`) · `4` relative `u32` TOCs · `196` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04bcb0`, `0x0e59d4`, `0x15a59c`, `0x1e3b16`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
