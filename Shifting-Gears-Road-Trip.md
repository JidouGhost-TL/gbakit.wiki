# Shifting Gears - Road Trip

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6RE-r0-fe8256ea951832bf.html)** · **[Save Format Map](Shifting-Gears-Road-Trip-Save-map)**

- **Full Release Title:** Shifting Gears - Road Trip (USA)
- **Game Code / Family:** `A6RE` / `A6R`
- **Release Key:** `A6RE-r0-fe8256ea951832bf`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A6RE-r0-fe8256ea951832bf-boot.png) ![Loaded](screenshots/A6RE-r0-fe8256ea951832bf-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shifting Gears - Road Trip Save Map](Shifting-Gears-Road-Trip-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shifting-gears-road-trip/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1904` · RLE (`0x30`): `1384` · Compressed Pointer Tables: `19` · SDK Save Tags: `SRAM_F_V102`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,933,405 B (2.80 MiB) (69.94%) | 3,964 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 43,652 B (42.6 KiB) (1.04%) | 1 |
| **Unknown** | 1,217,247 B (1.16 MiB) (29.02%) | 2,786 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 6,751 |
| **Coverage %** | **70.98%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 4,008 / 6,751 (59.37%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (2,001 · 1,750,662 B (1.67 MiB)) · `compress.bios-rle` (1,536 · 830,335 B (810.9 KiB)) · `compress.bios-huffman` (236 · 335,624 B (327.8 KiB)) · `gfx.gba-palette` (189 · 15,648 B (15.3 KiB)) · `audio.m4a-song-table` (1 · 944 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00340330` | 741,964 B (724.6 KiB) | `6.689` bits/B | 8 |
| `0x00317229` | 167,255 B (163.3 KiB) | `6.186` bits/B | 0 |
| `0x000089EC` | 37,728 B (36.8 KiB) | `6.610` bits/B | 0 |
| `0x000174D0` | 37,420 B (36.5 KiB) | `6.551` bits/B | 0 |
| `0x00033124` | 35,704 B (34.9 KiB) | `6.660` bits/B | 1 |

- **Download Asset Map:** [`A6RE-r0-fe8256ea951832bf.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A6RE-r0-fe8256ea951832bf.asset-map.json.gz) (295,696 B (288.8 KiB))

```sh
gzip -dk A6RE-r0-fe8256ea951832bf.asset-map.json.gz && gbakit map verify rom.gba A6RE-r0-fe8256ea951832bf.asset-map.json
gbakit assets export rom.gba --asset-map A6RE-r0-fe8256ea951832bf.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman · custom 1-byte charmap (base 'A' = 0x26) (`17` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `18` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `180` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0365ec`, `0x03669c`, `0x036710` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x036610`, `0x0371cc`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x037778`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0377b0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03771c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x03777c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x037464`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x037480`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x03743c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x037780`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x049b30`, `0x05880e`, `0x06ba04`, `0x08a22a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
