# TOCA World Touring Cars

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATQP-r0-6d5782b97029e083.html)** · **[Save Format Map](TOCA-World-Touring-Cars-Save-map)**

- **Full Release Title:** TOCA World Touring Cars (Europe)
- **Game Code / Family:** `ATQP` / `ATQ`
- **Release Key:** `ATQP-r0-6d5782b97029e083`
- **Engine / SDK Community:** `comm-070`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ATQP-r0-6d5782b97029e083-boot.png) ![Loaded](screenshots/ATQP-r0-6d5782b97029e083-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TOCA World Touring Cars Save Map](TOCA-World-Touring-Cars-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/toca-world-touring-cars/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `314` · RLE (`0x30`): `0` · Compressed Pointer Tables: `126` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 958,064 B (935.6 KiB) (11.42%) | 1,244 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 571,988 B (558.6 KiB) (6.82%) | 1 |
| **Unknown** | 6,858,556 B (6.54 MiB) (81.76%) | 1,050 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,295 |
| **Coverage %** | **18.24%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,272 / 2,295 (55.42%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (302 · 615,760 B (601.3 KiB)) · `gfx.gba-palette` (941 · 342,112 B (334.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000291A4` | 485,588 B (474.2 KiB) | `6.145` bits/B | 0 |
| `0x00141ED8` | 151,888 B (148.3 KiB) | `0.435` bits/B | 0 |
| `0x00294700` | 148,836 B (145.3 KiB) | `4.591` bits/B | 0 |
| `0x002CC80C` | 147,204 B (143.8 KiB) | `4.520` bits/B | 0 |
| `0x00566D6C` | 138,132 B (134.9 KiB) | `4.407` bits/B | 0 |

- **Download Asset Map:** [`ATQP-r0-6d5782b97029e083.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ATQP-r0-6d5782b97029e083.asset-map.json.gz) (145,243 B (141.8 KiB))

```sh
gzip -dk ATQP-r0-6d5782b97029e083.asset-map.json.gz && gbakit map verify rom.gba ATQP-r0-6d5782b97029e083.asset-map.json
gbakit assets export rom.gba --asset-map ATQP-r0-6d5782b97029e083.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`160` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `23` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `3` · RLE `0x14/15`: `27`
- **Scene & Packaging Footprint:** `48` ROM pointer tables (`≥32` entries, `0` `≥200`) · `5` relative `u32` TOCs · `255` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025d54`, `0x026280`, `0x0262b4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x026768`, `0x0267f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
