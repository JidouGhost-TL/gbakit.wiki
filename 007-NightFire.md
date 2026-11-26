# 007 - NightFire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7OE-r0-b39b223cfa5a6e19.html)** · **[Save Format Map](007-NightFire-Save-map)**

- **Full Release Title:** 007 - NightFire (USA, Europe) (En,Fr,De)
- **Game Code / Family:** `A7OE` / `A7O`
- **Release Key:** `A7OE-r0-b39b223cfa5a6e19`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A7OE-r0-b39b223cfa5a6e19-boot.png) ![Loaded](screenshots/A7OE-r0-b39b223cfa5a6e19-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[007 - NightFire Save Map](007-NightFire-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/007-nightfire/007-nightfire.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/007-nightfire/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 985,980 B (962.9 KiB) (11.75%) | 414 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 128 B (0.00%) | 1 |
| **Unknown** | 7,402,500 B (7.06 MiB) (88.24%) | 302 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 717 |
| **Coverage %** | **11.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 307 / 717 (42.82%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (110 · 949,692 B (927.4 KiB)) · `gfx.gba-palette` (303 · 36,096 B (35.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00721700` | 911,488 B (890.1 KiB) | `7.304` bits/B | 0 |
| `0x006253A2` | 896,094 B (875.1 KiB) | `6.674` bits/B | 0 |
| `0x0040F170` | 409,272 B (399.7 KiB) | `5.036` bits/B | 0 |
| `0x004A4868` | 354,312 B (346.0 KiB) | `5.524` bits/B | 0 |
| `0x0024C954` | 345,652 B (337.6 KiB) | `5.373` bits/B | 0 |

- **Download Asset Map:** [`A7OE-r0-b39b223cfa5a6e19.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/A7OE-r0-b39b223cfa5a6e19.asset-map.json.gz) (47,883 B (46.8 KiB))

```sh
gzip -dk A7OE-r0-b39b223cfa5a6e19.asset-map.json.gz && gbakit map verify rom.gba A7OE-r0-b39b223cfa5a6e19.asset-map.json
gbakit assets export rom.gba --asset-map A7OE-r0-b39b223cfa5a6e19.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`668` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `11` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `3` ROM pointer tables (`≥32` entries, `0` `≥200`) · `13` relative `u32` TOCs · `205` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `kennwort`, `mot de passe`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x14a3cc`, `0x243a2c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1e06f0`, `0x1fc0d8`, `0x24480c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x218d04`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0dc020`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1fe344`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x126aa0`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x244164`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x1bbf94`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x29fef0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x55f83e`, `0x56d9b6`, `0x6683f6`, `0x695924`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
