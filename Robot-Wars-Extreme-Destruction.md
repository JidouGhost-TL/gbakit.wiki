# Robot Wars - Extreme Destruction

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARSP-r0-a019c481d0158319.html)** · **[Save Format Map](Robot-Wars-Extreme-Destruction-Save-map)**

- **Full Release Title:** Robot Wars - Extreme Destruction (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ARSP` / `ARS`
- **Release Key:** `ARSP-r0-a019c481d0158319`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ARSP-r0-a019c481d0158319-boot.png) ![Loaded](screenshots/ARSP-r0-a019c481d0158319-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Robot Wars - Extreme Destruction Save Map](Robot-Wars-Extreme-Destruction-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/robot-wars-extreme-destruction/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 378,535 B (369.7 KiB) (9.02%) | 663 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 18,888 B (18.4 KiB) (0.45%) | 1 |
| **Unknown** | 3,796,881 B (3.62 MiB) (90.52%) | 592 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,256 |
| **Coverage %** | **9.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 686 / 1,256 (54.62%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (659 · 96,928 B (94.7 KiB)) · `compress.bios-rle` (1 · 12,867 B (12.6 KiB)) · `compress.bios-huffman` (1 · 6,404 B (6.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002D084C` | 587,700 B (573.9 KiB) | `6.822` bits/B | 0 |
| `0x0018BD30` | 377,320 B (368.5 KiB) | `7.707` bits/B | 1 |
| `0x0028007C` | 329,648 B (321.9 KiB) | `6.096` bits/B | 0 |
| `0x00370020` | 259,536 B (253.5 KiB) | `7.045` bits/B | 0 |
| `0x0024FD20` | 197,120 B (192.5 KiB) | `6.697` bits/B | 0 |

- **Download Asset Map:** [`ARSP-r0-a019c481d0158319.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ARSP-r0-a019c481d0158319.asset-map.json.gz) (73,531 B (71.8 KiB))

```sh
gzip -dk ARSP-r0-a019c481d0158319.asset-map.json.gz && gbakit map verify rom.gba ARSP-r0-a019c481d0158319.asset-map.json
gbakit assets export rom.gba --asset-map ARSP-r0-a019c481d0158319.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `1` · RLE `0x14/15`: `6`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `2` `≥200`) · `81` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x025678`, `0x0306f4`, `0x030738` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x030948`, `0x030998`, `0x030d00`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1c5264`, `0x215b92`, `0x2724ca`, `0x2806d0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
