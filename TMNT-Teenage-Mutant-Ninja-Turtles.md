# TMNT - Teenage Mutant Ninja Turtles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEXP-r0-405d0922e27b1448.html)** · **[Save Format Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**

- **Full Release Title:** TMNT - Teenage Mutant Ninja Turtles (Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `BEXP` / `BEX`
- **Release Key:** `BEXP-r0-405d0922e27b1448`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BEXP-r0-405d0922e27b1448-boot.png) ![Loaded](screenshots/BEXP-r0-405d0922e27b1448-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[TMNT - Teenage Mutant Ninja Turtles Save Map](TMNT-Teenage-Mutant-Ninja-Turtles-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tmnt-teenage-mutant-ninja-turtles/tmnt-teenage-mutant-ninja-turtles.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tmnt-teenage-mutant-ninja-turtles/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BEXE` (`BEXE-r0-9c9c62e06ba3763e`, header family `BEX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 102,008 B (99.6 KiB) (1.22%) | 657 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 231,312 B (225.9 KiB) (2.76%) | 1 |
| **Unknown** | 8,055,288 B (7.68 MiB) (96.03%) | 600 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,258 |
| **Coverage %** | **3.97%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 695 / 1,258 (55.25%) | — |

- **Top Identified Formats:** `compress.bios-huffman` (8 · 52,880 B (51.6 KiB)) · `gfx.gba-palette` (647 · 47,104 B (46.0 KiB)) · `audio.m4a-song-table` (1 · 1,832 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00321524` | 995,068 B (971.7 KiB) | `6.500` bits/B | 0 |
| `0x00508528` | 691,356 B (675.2 KiB) | `6.718` bits/B | 0 |
| `0x0009555C` | 499,256 B (487.6 KiB) | `7.149` bits/B | 0 |
| `0x006A6908` | 419,584 B (409.8 KiB) | `6.130` bits/B | 0 |
| `0x001B785C` | 378,572 B (369.7 KiB) | `7.917` bits/B | 3 |

- **Download Asset Map:** [`BEXE-r0-9c9c62e06ba3763e.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BEXE-r0-9c9c62e06ba3763e.asset-map.json.gz) (72,392 B (70.7 KiB))

```sh
gzip -dk BEXE-r0-9c9c62e06ba3763e.asset-map.json.gz && gbakit map verify rom.gba BEXE-r0-9c9c62e06ba3763e.asset-map.json
gbakit assets export rom.gba --asset-map BEXE-r0-9c9c62e06ba3763e.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`668` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `25`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `1` `≥200`) · `32` relative `u32` TOCs · `380` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f013e`, `0x11a90e`, `0x11a932`, `0x14fb34`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
