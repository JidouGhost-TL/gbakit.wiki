# 2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCVE-r0-c1b8c1ba5ab37656.html)** · **[Save Format Map](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase-Save-map)**

- **Full Release Title:** 2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase (USA) (En,Fr,De+En)
- **Game Code / Family:** `BCVE` / `BCV`
- **Release Key:** `BCVE-r0-c1b8c1ba5ab37656`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCVE-r0-c1b8c1ba5ab37656-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[2 Games in 1 - Scooby-Doo! - Mystery Mayhem + Scooby-Doo and the Cyber Chase Save Map](2-Games-in-1-Scooby-Doo-Mystery-Mayhem-Scooby-Doo-and-the-Cyber-Chase-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/2-games-in-1-scooby-doo-mystery-mayhem-scooby-doo-and-the-cyber-chase/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 902,109 B (881.0 KiB) (10.75%) | 1,479 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 220 B (0.00%) | 1 |
| **Unknown** | 7,486,279 B (7.14 MiB) (89.24%) | 1,194 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,674 |
| **Coverage %** | **10.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,615 / 2,674 (60.40%) | — |

- **Top Identified Formats:** `audio.gax-sample` (111 · 752,325 B (734.7 KiB)) · `gfx.gba-palette` (1,366 · 149,312 B (145.8 KiB)) · `compress.bios-huffman` (1 · 280 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x004685A0` | 576,104 B (562.6 KiB) | `6.512` bits/B | 0 |
| `0x00118200` | 526,696 B (514.4 KiB) | `7.307` bits/B | 0 |
| `0x0034346C` | 390,612 B (381.5 KiB) | `6.285` bits/B | 0 |
| `0x00558CAC` | 195,548 B (191.0 KiB) | `4.512` bits/B | 0 |
| `0x002F0450` | 195,504 B (190.9 KiB) | `5.065` bits/B | 0 |

- **Download Asset Map:** [`BCVE-r0-c1b8c1ba5ab37656.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BCVE-r0-c1b8c1ba5ab37656.asset-map.json.gz) (154,934 B (151.3 KiB))

```sh
gzip -dk BCVE-r0-c1b8c1ba5ab37656.asset-map.json.gz && gbakit map verify rom.gba BCVE-r0-c1b8c1ba5ab37656.asset-map.json
gbakit assets export rom.gba --asset-map BCVE-r0-c1b8c1ba5ab37656.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`241` ASCII strings · `19` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `12` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `50` ROM pointer tables (`≥32` entries, `8` `≥200`) · `149` relative `u32` TOCs · `480` OAM metasprite hits · FourCC archives: `GAX2`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ123456789` @ `0x7fae1c`
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x002490`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x003230`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0031f8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x3f806c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x3f8070`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x002494`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x3f8060`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x131b4c`, `0x134df8`, `0x3ab998`, `0x460262`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
