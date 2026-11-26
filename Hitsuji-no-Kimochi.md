# Hitsuji no Kimochi.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHIJ-r0-513e6e6f8fda8739.html)** · **[Save Format Map](Hitsuji-no-Kimochi-Save-map)**

- **Full Release Title:** Hitsuji no Kimochi. (Japan)
- **Game Code / Family:** `AHIJ` / `AHI`
- **Release Key:** `AHIJ-r0-513e6e6f8fda8739`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AHIJ-r0-513e6e6f8fda8739-boot.png) ![Loaded](screenshots/AHIJ-r0-513e6e6f8fda8739-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hitsuji no Kimochi. Save Map](Hitsuji-no-Kimochi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hitsuji-no-kimochi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `15` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 236,085 B (230.6 KiB) (5.63%) | 702 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 20,140 B (19.7 KiB) (0.48%) | 1 |
| **Unknown** | 3,938,079 B (3.76 MiB) (93.89%) | 607 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,310 |
| **Coverage %** | **6.11%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 764 / 1,310 (58.32%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (16 · 143,869 B (140.5 KiB)) · `gfx.gba-palette` (684 · 91,488 B (89.3 KiB)) · `audio.m4a-song-table` (1 · 536 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000CB5A0` | 1,102,812 B (1.05 MiB) | `7.852` bits/B | 0 |
| `0x002C926C` | 1,007,344 B (983.7 KiB) | `7.861` bits/B | 0 |
| `0x003C74F8` | 200,728 B (196.0 KiB) | `7.930` bits/B | 0 |
| `0x00231430` | 143,760 B (140.4 KiB) | `5.850` bits/B | 0 |
| `0x002105A8` | 134,760 B (131.6 KiB) | `6.744` bits/B | 0 |

- **Download Asset Map:** [`AHIJ-r0-513e6e6f8fda8739.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHIJ-r0-513e6e6f8fda8739.asset-map.json.gz) (81,666 B (79.8 KiB))

```sh
gzip -dk AHIJ-r0-513e6e6f8fda8739.asset-map.json.gz && gbakit map verify rom.gba AHIJ-r0-513e6e6f8fda8739.asset-map.json
gbakit assets export rom.gba --asset-map AHIJ-r0-513e6e6f8fda8739.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`585` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `3` · RLE `0x14/15`: `22`
- **Scene & Packaging Footprint:** `49` ROM pointer tables (`≥32` entries, `6` `≥200`) · `10` relative `u32` TOCs · `118` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0eb4c4`, `0x1316a8`, `0x135210`, `0x17968c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
