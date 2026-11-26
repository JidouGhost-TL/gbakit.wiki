# Backyard Basketball

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AYBE-r0-c1a029c897d3fa94.html)** · **[Save Format Map](Backyard-Basketball-Save-map)**

- **Full Release Title:** Backyard Basketball (USA)
- **Game Code / Family:** `AYBE` / `AYB`
- **Release Key:** `AYBE-r0-c1a029c897d3fa94`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AYBE-r0-c1a029c897d3fa94-boot.png) ![Loaded](screenshots/AYBE-r0-c1a029c897d3fa94-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Backyard Basketball Save Map](Backyard-Basketball-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/backyard-basketball/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `39` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 13,248 B (12.9 KiB) (0.32%) | 184 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 102,636 B (100.2 KiB) (2.45%) | 1 |
| **Unknown** | 4,078,420 B (3.89 MiB) (97.24%) | 170 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 355 |
| **Coverage %** | **2.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 193 / 355 (54.37%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (183 · 13,056 B (12.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00210628` | 1,591,008 B (1.52 MiB) | `4.203` bits/B | 0 |
| `0x0008FEF8` | 634,288 B (619.4 KiB) | `6.050` bits/B | 0 |
| `0x00394F08` | 335,836 B (328.0 KiB) | `7.625` bits/B | 0 |
| `0x001D1AC8` | 256,832 B (250.8 KiB) | `3.869` bits/B | 0 |
| `0x0013FE0C` | 197,108 B (192.5 KiB) | `3.609` bits/B | 0 |

- **Download Asset Map:** [`AYBE-r0-c1a029c897d3fa94.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AYBE-r0-c1a029c897d3fa94.asset-map.json.gz) (21,321 B (20.8 KiB))

```sh
gzip -dk AYBE-r0-c1a029c897d3fa94.asset-map.json.gz && gbakit map verify rom.gba AYBE-r0-c1a029c897d3fa94.asset-map.json
gbakit assets export rom.gba --asset-map AYBE-r0-c1a029c897d3fa94.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`798` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `12` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `17` relative `u32` TOCs · `108` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x05b948`, `0x05baec`, `0x05bbb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x05baac`, `0x05bbc4`, `0x05bfe8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07712e`, `0x0bf4f2`, `0x308496`, `0x321a68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
