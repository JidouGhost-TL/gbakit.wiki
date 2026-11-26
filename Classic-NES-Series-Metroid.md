# Classic NES Series - Metroid

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FMRE-r0-038ee8d37fadf771.html)** · **[Save Format Map](Classic-NES-Series-Metroid-Save-map)**

- **Full Release Title:** Classic NES Series - Metroid (USA, Europe)
- **Game Code / Family:** `FMRE` / `FMR`
- **Release Key:** `FMRE-r0-038ee8d37fadf771`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FMRE-r0-038ee8d37fadf771-boot.png) ![Loaded](screenshots/FMRE-r0-038ee8d37fadf771-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Metroid Save Map](Classic-NES-Series-Metroid-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-metroid/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,856 B (1.8 KiB) (0.18%) | 23 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,046,720 B (1022.2 KiB) (99.82%) | 23 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 46 |
| **Coverage %** | **0.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 23 / 46 (50.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (22 · 1,664 B (1.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00080328` | 523,480 B (511.2 KiB) | `8.000` bits/B | 0 |
| `0x00040028` | 261,852 B (255.7 KiB) | `8.000` bits/B | 0 |
| `0x00002B58` | 251,056 B (245.2 KiB) | `7.820` bits/B | 0 |
| `0x00001010` | 2,884 B (2.8 KiB) | `5.959` bits/B | 0 |
| `0x000000C0` | 1,856 B (1.8 KiB) | `6.254` bits/B | 1 |

- **Download Asset Map:** [`FMRE-r0-038ee8d37fadf771.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FMRE-r0-038ee8d37fadf771.asset-map.json.gz) (3,078 B (3.0 KiB))

```sh
gzip -dk FMRE-r0-038ee8d37fadf771.asset-map.json.gz && gbakit map verify rom.gba FMRE-r0-038ee8d37fadf771.asset-map.json
gbakit assets export rom.gba --asset-map FMRE-r0-038ee8d37fadf771.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `8` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `62` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a2cde`, `0x0b7730`, `0x0dc596`, `0x0e3a6c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
