# Disney Sports - Snowboarding

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A5DE-r0-919f99362d732528.html)** · **[Save Format Map](Disney-Sports-Snowboarding-Save-map)**

- **Full Release Title:** Disney Sports - Snowboarding (USA)
- **Game Code / Family:** `A5DE` / `A5D`
- **Release Key:** `A5DE-r0-919f99362d732528`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A5DE-r0-919f99362d732528-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Disney Sports - Snowboarding Save Map](Disney-Sports-Snowboarding-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/disney-sports-snowboarding/disney-sports-snowboarding.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/disney-sports-snowboarding/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `13` · **Caller Chains:** `1` · **Python-Verified Checksums:** `2`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 168,217 B (164.3 KiB) (1.00%) | 1,565 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 750,984 B (733.4 KiB) (4.48%) | 1 |
| **Unknown** | 15,858,015 B (15.12 MiB) (94.52%) | 1,295 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 2,861 |
| **Coverage %** | **5.48%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,731 / 2,861 (60.50%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,563 · 160,896 B (157.1 KiB)) · `compress.bios-rle` (1 · 7,129 B (7.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00802CEC` | 1,063,572 B (1.01 MiB) | `6.956` bits/B | 0 |
| `0x00E00560` | 1,029,536 B (1005.4 KiB) | `7.138` bits/B | 0 |
| `0x006A76F4` | 1,002,628 B (979.1 KiB) | `7.090` bits/B | 0 |
| `0x004B2870` | 679,908 B (664.0 KiB) | `7.001` bits/B | 0 |
| `0x0041ED20` | 604,976 B (590.8 KiB) | `7.081` bits/B | 0 |

- **Download Asset Map:** [`A5DE-r0-919f99362d732528.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A5DE-r0-919f99362d732528.asset-map.json.gz) (169,673 B (165.7 KiB))

```sh
gzip -dk A5DE-r0-919f99362d732528.asset-map.json.gz && gbakit map verify rom.gba A5DE-r0-919f99362d732528.asset-map.json
gbakit assets export rom.gba --asset-map A5DE-r0-919f99362d732528.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`3` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `44` ROM pointer tables (`≥32` entries, `17` `≥200`) · `33` relative `u32` TOCs · `140` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00035c`, `0x09aed0`, `0x09af10` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09de8c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a6b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00aaa0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00a878`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x00aaa4`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00a6b0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x00a6ec`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x009e7c`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x00a6ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x36f33a`, `0xe727e0`, `0xebfe22`, `0xecb566`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
