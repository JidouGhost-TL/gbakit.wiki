# Monster House

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BQ7P-r0-8110f704ea9727f4.html)** · **[Save Format Map](Monster-House-Save-map)**

- **Full Release Title:** Monster House (Europe)
- **Game Code / Family:** `BQ7P` / `BQ7`
- **Release Key:** `BQ7P-r0-8110f704ea9727f4`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BQ7P-r0-8110f704ea9727f4-boot.png) ![Loaded](screenshots/BQ7P-r0-8110f704ea9727f4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Monster House Save Map](Monster-House-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/monster-house/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BQ7E` (`BQ7E-r0-b536b125953d4087`, header family `BQ7`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,173,657 B (1.12 MiB) (13.99%) | 809 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 15,496 B (15.1 KiB) (0.18%) | 1 |
| **Unknown** | 7,199,455 B (6.87 MiB) (85.82%) | 654 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,464 |
| **Coverage %** | **14.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 831 / 1,464 (56.76%) | — |

- **Top Identified Formats:** `audio.gax-sample` (120 · 1,112,321 B (1.06 MiB)) · `gfx.gba-palette` (687 · 60,864 B (59.4 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001D9534` | 6,434,372 B (6.14 MiB) | `5.836` bits/B | 0 |
| `0x000B2086` | 124,490 B (121.6 KiB) | `7.048` bits/B | 1 |
| `0x000D06F0` | 50,040 B (48.9 KiB) | `6.800` bits/B | 0 |
| `0x00080FC8` | 48,976 B (47.8 KiB) | `7.009` bits/B | 1 |
| `0x000173A8` | 41,568 B (40.6 KiB) | `6.561` bits/B | 0 |

- **Download Asset Map:** [`BQ7E-r0-b536b125953d4087.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BQ7E-r0-b536b125953d4087.asset-map.json.gz) (73,209 B (71.5 KiB))

```sh
gzip -dk BQ7E-r0-b536b125953d4087.asset-map.json.gz && gbakit map verify rom.gba BQ7E-r0-b536b125953d4087.asset-map.json
gbakit assets export rom.gba --asset-map BQ7E-r0-b536b125953d4087.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`75` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `67` ROM pointer tables (`≥32` entries, `1` `≥200`) · `138` relative `u32` TOCs · `255` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03304c`, `0x03317c`, `0x037834` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x037950`, `0x0379b4`, `0x037a20`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x032614`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x7f832c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0325dc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x7f8334`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x7f8338`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x7f8328`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04990e`, `0x49cc34`, `0x49cdf4`, `0x49d4f4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
