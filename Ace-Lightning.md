# Ace Lightning

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALXP-r0-ed65e2d655c61691.html)** · **[Save Format Map](Ace-Lightning-Save-map)**

- **Full Release Title:** Ace Lightning (Europe)
- **Game Code / Family:** `ALXP` / `ALX`
- **Release Key:** `ALXP-r0-ed65e2d655c61691`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALXP-r0-ed65e2d655c61691-boot.png) ![Loaded](screenshots/ALXP-r0-ed65e2d655c61691-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ace Lightning Save Map](Ace-Lightning-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ace-lightning/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `22` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 376,148 B (367.3 KiB) (8.97%) | 265 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 77,452 B (75.6 KiB) (1.85%) | 1 |
| **Unknown** | 3,740,704 B (3.57 MiB) (89.19%) | 264 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 530 |
| **Coverage %** | **10.81%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 216 / 530 (40.75%) | — |

- **Top Identified Formats:** `audio.konami-sample` (54 · 332,276 B (324.5 KiB)) · `gfx.gba-palette` (210 · 43,680 B (42.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00284E20` | 439,540 B (429.2 KiB) | `6.985` bits/B | 0 |
| `0x00350854` | 194,476 B (189.9 KiB) | `5.434` bits/B | 0 |
| `0x00188020` | 178,144 B (174.0 KiB) | `6.833` bits/B | 0 |
| `0x00112ADC` | 165,156 B (161.3 KiB) | `4.914` bits/B | 0 |
| `0x001F3B20` | 125,152 B (122.2 KiB) | `7.054` bits/B | 0 |

- **Download Asset Map:** [`ALXP-r0-ed65e2d655c61691.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALXP-r0-ed65e2d655c61691.asset-map.json.gz) (32,503 B (31.7 KiB))

```sh
gzip -dk ALXP-r0-ed65e2d655c61691.asset-map.json.gz && gbakit map verify rom.gba ALXP-r0-ed65e2d655c61691.asset-map.json
gbakit assets export rom.gba --asset-map ALXP-r0-ed65e2d655c61691.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `7` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `3` relative `u32` TOCs · `399` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a111a`, `0x3d7514`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
