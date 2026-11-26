# LEGO Racers 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALRE-r0-ea2cf5aaa5df5841.html)** · **[Save Format Map](LEGO-Racers-2-Save-map)**

- **Full Release Title:** LEGO Racers 2 (USA) (En,Fr)
- **Game Code / Family:** `ALRE` / `ALR`
- **Release Key:** `ALRE-r0-ea2cf5aaa5df5841`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[LEGO Racers 2 Save Map](LEGO-Racers-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lego-racers-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `769` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V120`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 377,425 B (368.6 KiB) (4.50%) | 1,168 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 99,660 B (97.3 KiB) (1.19%) | 1 |
| **Unknown** | 7,911,523 B (7.55 MiB) (94.31%) | 1,130 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,299 |
| **Coverage %** | **5.69%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,156 / 2,299 (50.28%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (22 · 141,991 B (138.7 KiB)) · `audio.konami-sample` (36 · 122,612 B (119.7 KiB)) · `gfx.gba-palette` (1,108 · 110,336 B (107.8 KiB)) · `compress.bios-rle` (1 · 2,294 B (2.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00524324` | 818,944 B (799.8 KiB) | `7.541` bits/B | 0 |
| `0x004918D2` | 600,626 B (586.5 KiB) | `7.580` bits/B | 0 |
| `0x00730A00` | 308,976 B (301.7 KiB) | `6.495` bits/B | 0 |
| `0x005EC244` | 254,756 B (248.8 KiB) | `7.554` bits/B | 0 |
| `0x0062A588` | 223,352 B (218.1 KiB) | `7.303` bits/B | 0 |

- **Download Asset Map:** [`ALRE-r0-ea2cf5aaa5df5841.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/ALRE-r0-ea2cf5aaa5df5841.asset-map.json.gz) (136,281 B (133.1 KiB))

```sh
gzip -dk ALRE-r0-ea2cf5aaa5df5841.asset-map.json.gz && gbakit map verify rom.gba ALRE-r0-ea2cf5aaa5df5841.asset-map.json
gbakit assets export rom.gba --asset-map ALRE-r0-ea2cf5aaa5df5841.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`6,360` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `53` · Huffman `0x13`: `19` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `6` ROM pointer tables (`≥32` entries, `1` `≥200`) · `11` relative `u32` TOCs · `186` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003508`, `0x0037fc`, `0x003900` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x003814`, `0x0038f8`, `0x686040`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x685d54`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x686048`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x685d3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a7010`, `0x267698`, `0x4b8812`, `0x4da2dc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
