# Contra Advance - The Alien Wars EX

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AAWE-r0-534e15112a285464.html)**

- **Full Release Title:** Contra Advance - The Alien Wars EX (USA)
- **Game Code / Family:** `AAWE` / `AAW`
- **Release Key:** `AAWE-r0-534e15112a285464`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AAWE-r0-534e15112a285464-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** 30 Lives / Stage Select Combo
- **Button Sequence:** `DOWN, DOWN, UP, UP, RIGHT, LEFT, RIGHT, LEFT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001A50`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime ('All right!') and Stage Select menu becomes selectable

```sh
gbakit cheat verify ACAE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACAE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACAE_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 165,002 B (161.1 KiB) (3.93%) | 1,318 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 441,601 B (431.3 KiB) (10.53%) | 1 |
| **Unknown** | 3,587,701 B (3.42 MiB) (85.54%) | 1,207 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 2,526 |
| **Coverage %** | **14.46%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,531 / 2,526 (60.61%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,315 · 121,280 B (118.4 KiB)) · `compress.bios-huffman` (1 · 38,554 B (37.7 KiB)) · `audio.m4a-song-table` (1 · 4,976 B (4.9 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000A0728` | 196,836 B (192.2 KiB) | `7.737` bits/B | 0 |
| `0x00003BE8` | 187,612 B (183.2 KiB) | `6.561` bits/B | 0 |
| `0x0013406C` | 185,212 B (180.9 KiB) | `7.140` bits/B | 0 |
| `0x00161408` | 136,416 B (133.2 KiB) | `6.569` bits/B | 0 |
| `0x00033D20` | 100,764 B (98.4 KiB) | `6.671` bits/B | 1 |

- **Download Asset Map:** [`AAWE-r0-534e15112a285464.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AAWE-r0-534e15112a285464.asset-map.json.gz) (173,691 B (169.6 KiB))

```sh
gzip -dk AAWE-r0-534e15112a285464.asset-map.json.gz && gbakit map verify rom.gba AAWE-r0-534e15112a285464.asset-map.json
gbakit assets export rom.gba --asset-map AAWE-r0-534e15112a285464.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`5` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `18` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `21` ROM pointer tables (`≥32` entries, `1` `≥200`) · `2` relative `u32` TOCs · `309` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x04980c`, `0x049898`, `0x049c74` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04978c`, `0x0498a4`, `0x049914`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x2900b8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x290134`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a6d52`, `0x0ca542`, `0x0ca672`, `0x1368c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
