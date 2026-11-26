# Tak and the Power of Juju

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BJUE-r0-b1dea3c30fd2d2d3.html)** · **[Save Format Map](Tak-and-the-Power-of-Juju-Save-map)**

- **Full Release Title:** Tak and the Power of Juju (USA)
- **Game Code / Family:** `BJUE` / `BJU`
- **Release Key:** `BJUE-r0-b1dea3c30fd2d2d3`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tak and the Power of Juju Save Map](Tak-and-the-Power-of-Juju-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tak-and-the-power-of-juju/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,235,310 B (2.13 MiB) (26.65%) | 1,721 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,386,632 B (1.32 MiB) (16.53%) | 1 |
| **Unknown** | 4,766,666 B (4.55 MiB) (56.82%) | 1,633 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,355 |
| **Coverage %** | **43.18%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,636 / 3,355 (48.76%) | — |

- **Top Identified Formats:** `audio.konami-sample` (191 · 1,996,110 B (1.90 MiB)) · `gfx.gba-palette` (1,529 · 239,008 B (233.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001B0858` | 256,640 B (250.6 KiB) | `6.677` bits/B | 0 |
| `0x0024BA04` | 216,204 B (211.1 KiB) | `6.906` bits/B | 0 |
| `0x003A4690` | 201,412 B (196.7 KiB) | `6.710` bits/B | 0 |
| `0x00335488` | 193,716 B (189.2 KiB) | `6.941` bits/B | 0 |
| `0x002D404C` | 158,760 B (155.0 KiB) | `6.639` bits/B | 0 |

- **Download Asset Map:** [`BJUE-r0-b1dea3c30fd2d2d3.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BJUE-r0-b1dea3c30fd2d2d3.asset-map.json.gz) (189,797 B (185.3 KiB))

```sh
gzip -dk BJUE-r0-b1dea3c30fd2d2d3.asset-map.json.gz && gbakit map verify rom.gba BJUE-r0-b1dea3c30fd2d2d3.asset-map.json
gbakit assets export rom.gba --asset-map BJUE-r0-b1dea3c30fd2d2d3.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`146` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `0` `≥200`) · `291` relative `u32` TOCs · `263` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x068648`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x10e85c`, `0x10ec26`, `0x10fcba`, `0x10fcf0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
