# Harry Potter and the Chamber of Secrets

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7HE-r0-1167fc07fdeb746a.html)** · **[Save Format Map](Harry-Potter-and-the-Chamber-of-Secrets-Save-map)**

- **Full Release Title:** Harry Potter and the Chamber of Secrets (USA, Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da)
- **Game Code / Family:** `A7HE` / `A7H`
- **Release Key:** `A7HE-r0-1167fc07fdeb746a`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A7HE-r0-1167fc07fdeb746a-boot.png) ![Loaded](screenshots/A7HE-r0-1167fc07fdeb746a-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harry Potter and the Chamber of Secrets Save Map](Harry-Potter-and-the-Chamber-of-Secrets-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harry-potter-and-the-chamber-of-secrets/harry-potter-and-the-chamber-of-secrets.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harry-potter-and-the-chamber-of-secrets/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4890` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,404,955 B (1.34 MiB) (16.75%) | 3,000 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 62,052 B (60.6 KiB) (0.74%) | 1 |
| **Unknown** | 6,921,601 B (6.60 MiB) (82.51%) | 2,846 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 5,847 |
| **Coverage %** | **17.49%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,996 / 5,847 (51.24%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (277 · 647,621 B (632.4 KiB)) · `audio.musyx-sample` (42 · 393,184 B (384.0 KiB)) · `gfx.gba-palette` (2,673 · 290,496 B (283.7 KiB)) · `compress.bios-huffman` (5 · 60,328 B (58.9 KiB)) · `compress.bios-rle` (2 · 13,134 B (12.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001D8C68` | 162,520 B (158.7 KiB) | `7.308` bits/B | 0 |
| `0x00356320` | 141,280 B (138.0 KiB) | `6.011` bits/B | 0 |
| `0x003C3C38` | 140,232 B (136.9 KiB) | `6.782` bits/B | 0 |
| `0x00229054` | 90,792 B (88.7 KiB) | `5.509` bits/B | 0 |
| `0x00210008` | 82,508 B (80.6 KiB) | `5.997` bits/B | 0 |

- **Download Asset Map:** [`A7HE-r0-1167fc07fdeb746a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7HE-r0-1167fc07fdeb746a.asset-map.json.gz) (375,293 B (366.5 KiB))

```sh
gzip -dk A7HE-r0-1167fc07fdeb746a.asset-map.json.gz && gbakit map verify rom.gba A7HE-r0-1167fc07fdeb746a.asset-map.json
gbakit assets export rom.gba --asset-map A7HE-r0-1167fc07fdeb746a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`13` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `0` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `34` ROM pointer tables (`≥32` entries, `1` `≥200`) · `6` relative `u32` TOCs · `231` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02ec48`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x02ec80`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x02ebdc`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x02ec4c`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x02e9fc`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x02ea18`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x02e9dc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x02ec50`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x139e24`, `0x16ef64`, `0x1e0572`, `0x20b64a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
