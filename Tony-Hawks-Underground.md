# Tony Hawk's Underground

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTOE-r0-74c7ac7cfdb488c1.html)** · **[Save Format Map](Tony-Hawks-Underground-Save-map)**

- **Full Release Title:** Tony Hawk's Underground (USA, Europe)
- **Game Code / Family:** `BTOE` / `BTO`
- **Release Key:** `BTOE-r0-74c7ac7cfdb488c1`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BTOE-r0-74c7ac7cfdb488c1-boot.png) ![Loaded](screenshots/BTOE-r0-74c7ac7cfdb488c1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Underground Save Map](Tony-Hawks-Underground-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-underground/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `57` · RLE (`0x30`): `146` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 788,003 B (769.5 KiB) (9.39%) | 1,026 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,600,605 B (7.25 MiB) (90.61%) | 765 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,791 |
| **Coverage %** | **9.39%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,099 / 1,791 (61.36%) | — |

- **Top Identified Formats:** `audio.gax-sample` (79 · 688,899 B (672.8 KiB)) · `gfx.gba-palette` (946 · 98,912 B (96.6 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000B3494` | 6,447,384 B (6.15 MiB) | `7.305` bits/B | 1 |
| `0x00782D4F` | 512,689 B (500.7 KiB) | `6.804` bits/B | 0 |
| `0x00022918` | 65,852 B (64.3 KiB) | `6.689` bits/B | 1 |
| `0x00010F00` | 49,812 B (48.6 KiB) | `6.592` bits/B | 0 |
| `0x000004A0` | 29,592 B (28.9 KiB) | `6.575` bits/B | 0 |

- **Download Asset Map:** [`BTOE-r0-74c7ac7cfdb488c1.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BTOE-r0-74c7ac7cfdb488c1.asset-map.json.gz) (105,271 B (102.8 KiB))

```sh
gzip -dk BTOE-r0-74c7ac7cfdb488c1.asset-map.json.gz && gbakit map verify rom.gba BTOE-r0-74c7ac7cfdb488c1.asset-map.json
gbakit assets export rom.gba --asset-map BTOE-r0-74c7ac7cfdb488c1.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`441` ASCII strings · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `101` ROM pointer tables (`≥32` entries, `2` `≥200`) · `36` relative `u32` TOCs · `258` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x03e3f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3b6840`, `0x3b8ec0`, `0x3b9a64`, `0x3be802`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
