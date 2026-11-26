# Classic NES Series - Castlevania

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FADE-r0-9e2b1feed479e904.html)** · **[Save Format Map](Classic-NES-Series-Castlevania-Save-map)**

- **Full Release Title:** Classic NES Series - Castlevania (USA)
- **Game Code / Family:** `FADE` / `FAD`
- **Release Key:** `FADE-r0-9e2b1feed479e904`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Castlevania Save Map](Classic-NES-Series-Castlevania-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-castlevania/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,656 B (2.6 KiB) (0.25%) | 18 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,045,920 B (1021.4 KiB) (99.75%) | 18 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 36 |
| **Coverage %** | **0.25%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 17 / 36 (47.22%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (17 · 2,464 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0009FE28` | 393,688 B (384.5 KiB) | `8.000` bits/B | 0 |
| `0x00040128` | 392,416 B (383.2 KiB) | `8.000` bits/B | 0 |
| `0x00020D28` | 127,488 B (124.5 KiB) | `7.999` bits/B | 0 |
| `0x000035CC` | 120,636 B (117.8 KiB) | `7.663` bits/B | 0 |
| `0x00000AA0` | 4,300 B (4.2 KiB) | `4.121` bits/B | 0 |

- **Download Asset Map:** [`FADE-r0-9e2b1feed479e904.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FADE-r0-9e2b1feed479e904.asset-map.json.gz) (2,671 B (2.6 KiB))

```sh
gzip -dk FADE-r0-9e2b1feed479e904.asset-map.json.gz && gbakit map verify rom.gba FADE-r0-9e2b1feed479e904.asset-map.json
gbakit assets export rom.gba --asset-map FADE-r0-9e2b1feed479e904.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `6` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `57` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x025cb2`, `0x05cd0a`, `0x069f26`, `0x074d48`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
