# V-Master Cross

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVMJ-r0-22b795f72e06389a.html)**

- **Full Release Title:** V-Master Cross (Japan)
- **Game Code / Family:** `AVMJ` / `AVM`
- **Release Key:** `AVMJ-r0-22b795f72e06389a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AVMJ-r0-22b795f72e06389a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0817f844)
- **Button Sequence:** `A, B, SELECT, START, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000248` · **ROM Table Address:** `0x0817f844`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AVMJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AVMJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AVMJ_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 573,551 B (560.1 KiB) (3.42%) | 2,513 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 771,157 B (753.1 KiB) (4.60%) | 1 |
| **Unknown** | 15,432,508 B (14.72 MiB) (91.98%) | 2,402 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 4,916 |
| **Coverage %** | **8.02%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,646 / 4,916 (53.82%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (2,413 · 544,256 B (531.5 KiB)) · `compress.bios-lz77` (98 · 26,743 B (26.1 KiB)) · `audio.m4a-song-table` (1 · 2,360 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00831544` | 7,415,399 B (7.07 MiB) | `5.839` bits/B | 1 |
| `0x0035DF38` | 379,868 B (371.0 KiB) | `7.070` bits/B | 0 |
| `0x002C7D54` | 315,248 B (307.9 KiB) | `7.259` bits/B | 0 |
| `0x002800C4` | 194,420 B (189.9 KiB) | `7.266` bits/B | 0 |
| `0x00222418` | 171,928 B (167.9 KiB) | `6.672` bits/B | 0 |

- **Download Asset Map:** [`AVMJ-r0-22b795f72e06389a.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AVMJ-r0-22b795f72e06389a.asset-map.json.gz) (283,692 B (277.0 KiB))

```sh
gzip -dk AVMJ-r0-22b795f72e06389a.asset-map.json.gz && gbakit map verify rom.gba AVMJ-r0-22b795f72e06389a.asset-map.json
gbakit assets export rom.gba --asset-map AVMJ-r0-22b795f72e06389a.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`13` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `7` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `3` `≥200`) · `5` relative `u32` TOCs · `166` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0b3608`, `0x0b36b0`, `0x0b36ec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0b41b8`, `0x3c5d2c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x061810`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x098930`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f2018`, `0x1f8356`, `0x1f8e82`, `0x29448c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
