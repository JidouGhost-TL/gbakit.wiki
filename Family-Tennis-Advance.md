# Family Tennis Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AATJ-r0-7bfcc48058d6602c.html)** · **[Save Format Map](Family-Tennis-Advance-Save-map)**

- **Full Release Title:** Family Tennis Advance (Japan)
- **Game Code / Family:** `AATJ` / `AAT`
- **Release Key:** `AATJ-r0-7bfcc48058d6602c`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AATJ-r0-7bfcc48058d6602c-boot.png) ![Loaded](screenshots/AATJ-r0-7bfcc48058d6602c-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Family Tennis Advance Save Map](Family-Tennis-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/family-tennis-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 363,736 B (355.2 KiB) (8.67%) | 1,063 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 770,384 B (752.3 KiB) (18.37%) | 1 |
| **Unknown** | 3,060,184 B (2.92 MiB) (72.96%) | 1,046 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,110 |
| **Coverage %** | **27.04%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,135 / 2,110 (53.79%) | — |

- **Top Identified Formats:** `rom.multiboot` (1 · 262,144 B (256.0 KiB)) · `gfx.gba-palette` (1,060 · 92,000 B (89.8 KiB)) · `compress.bios-rle` (1 · 9,400 B (9.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001E1CC0` | 606,920 B (592.7 KiB) | `6.275` bits/B | 0 |
| `0x00185350` | 368,256 B (359.6 KiB) | `6.496` bits/B | 0 |
| `0x00276D34` | 103,452 B (101.0 KiB) | `7.311` bits/B | 0 |
| `0x00290170` | 89,772 B (87.7 KiB) | `7.324` bits/B | 0 |
| `0x002A753C` | 81,172 B (79.3 KiB) | `7.383` bits/B | 0 |

- **Download Asset Map:** [`AATJ-r0-7bfcc48058d6602c.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AATJ-r0-7bfcc48058d6602c.asset-map.json.gz) (128,681 B (125.7 KiB))

```sh
gzip -dk AATJ-r0-7bfcc48058d6602c.asset-map.json.gz && gbakit map verify rom.gba AATJ-r0-7bfcc48058d6602c.asset-map.json
gbakit assets export rom.gba --asset-map AATJ-r0-7bfcc48058d6602c.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `7` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `88` ROM pointer tables (`≥32` entries, `8` `≥200`) · `0` relative `u32` TOCs · `158` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002618`, `0x002680`, `0x0026ac` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002a20`, `0x002c00`, `0x002c64`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01dcb2`, `0x1530c2`, `0x1b531e`, `0x2728be`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
