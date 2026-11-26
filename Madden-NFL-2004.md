# Madden NFL 2004

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMDE-r0-a5a607535a377b55.html)** · **[Save Format Map](Madden-NFL-2004-Save-map)**

- **Full Release Title:** Madden NFL 2004 (USA)
- **Game Code / Family:** `BMDE` / `BMD`
- **Release Key:** `BMDE-r0-a5a607535a377b55`
- **Engine / SDK Community:** `comm-032`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BMDE-r0-a5a607535a377b55-boot.png) ![Loaded](screenshots/BMDE-r0-a5a607535a377b55-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2004 Save Map](Madden-NFL-2004-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2004/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 11,120 B (10.9 KiB) (0.27%) | 89 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 53,450 B (52.2 KiB) (1.27%) | 1 |
| **Unknown** | 4,129,734 B (3.94 MiB) (98.46%) | 89 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 179 |
| **Coverage %** | **1.54%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 89 / 179 (49.72%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (87 · 10,464 B (10.2 KiB)) · `audio.m4a-song-table` (1 · 464 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0018C808` | 475,376 B (464.2 KiB) | `0.700` bits/B | 0 |
| `0x0009FF18` | 329,204 B (321.5 KiB) | `6.800` bits/B | 0 |
| `0x00383858` | 297,248 B (290.3 KiB) | `6.392` bits/B | 0 |
| `0x00322B20` | 284,780 B (278.1 KiB) | `4.061` bits/B | 0 |
| `0x00241D28` | 254,712 B (248.7 KiB) | `5.030` bits/B | 0 |

- **Download Asset Map:** [`BMDE-r0-a5a607535a377b55.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BMDE-r0-a5a607535a377b55.asset-map.json.gz) (11,521 B (11.3 KiB))

```sh
gzip -dk BMDE-r0-a5a607535a377b55.asset-map.json.gz && gbakit map verify rom.gba BMDE-r0-a5a607535a377b55.asset-map.json
gbakit assets export rom.gba --asset-map BMDE-r0-a5a607535a377b55.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `115` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0079ec`, `0x007a18`, `0x007c70` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002d0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0077b0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x007820`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0077b8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0077f8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0077fc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0077bc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0077f4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01c196`, `0x0d1ab2`, `0x1749a0`, `0x2d4fc8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
