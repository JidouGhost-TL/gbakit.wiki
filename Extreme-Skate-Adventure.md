# Extreme Skate Adventure

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BESE-r1-da101d63777c3fcd.html)** · **[Save Format Map](Extreme-Skate-Adventure-Save-map)**

- **Full Release Title:** Extreme Skate Adventure (USA) (Rev 1)
- **Game Code / Family:** `BESE` / `BES`
- **Release Key:** `BESE-r1-da101d63777c3fcd`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Extreme Skate Adventure Save Map](Extreme-Skate-Adventure-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/extreme-skate-adventure/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,117,752 B (1.07 MiB) (13.32%) | 1,222 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 7,270,856 B (6.93 MiB) (86.68%) | 1,021 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,243 |
| **Coverage %** | **13.32%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,272 / 2,243 (56.71%) | — |

- **Top Identified Formats:** `audio.gax-sample` (87 · 748,662 B (731.1 KiB)) · `compress.bios-lz77` (94 · 166,080 B (162.2 KiB)) · `gfx.gba-palette` (1,039 · 155,648 B (152.0 KiB)) · `compress.bios-huffman` (1 · 47,170 B (46.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0048130E` | 3,665,138 B (3.50 MiB) | `6.703` bits/B | 0 |
| `0x0043FF28` | 249,788 B (243.9 KiB) | `4.649` bits/B | 0 |
| `0x00410828` | 194,272 B (189.7 KiB) | `4.862` bits/B | 0 |
| `0x0027011C` | 177,640 B (173.5 KiB) | `6.908` bits/B | 0 |
| `0x003B532C` | 173,792 B (169.7 KiB) | `4.614` bits/B | 0 |

- **Download Asset Map:** [`BESE-r1-da101d63777c3fcd.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BESE-r1-da101d63777c3fcd.asset-map.json.gz) (128,061 B (125.1 KiB))

```sh
gzip -dk BESE-r1-da101d63777c3fcd.asset-map.json.gz && gbakit map verify rom.gba BESE-r1-da101d63777c3fcd.asset-map.json
gbakit assets export rom.gba --asset-map BESE-r1-da101d63777c3fcd.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`424` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `2` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `2` `≥200`) · `32` relative `u32` TOCs · `241` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x01eb48`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2e4df4`, `0x5c5b34`, `0x5c665c`, `0x5c97a6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
