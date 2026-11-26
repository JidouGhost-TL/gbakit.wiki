# Black Black - Bura Bura

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWEJ-r0-94f0c91238907564.html)**

- **Full Release Title:** Black Black - Bura Bura (Japan)
- **Game Code / Family:** `AWEJ` / `AWE`
- **Release Key:** `AWEJ-r0-94f0c91238907564`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AWEJ-r0-94f0c91238907564-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0805b3e0)
- **Button Sequence:** `A, B, SELECT, RIGHT, LEFT, A, RIGHT, UP, SELECT, SELECT, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300195B` · **ROM Table Address:** `0x0805b3e0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AWEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AWEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AWEJ_reaction.png) |

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 64,556 B (63.0 KiB) (0.77%) | 637 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 270,752 B (264.4 KiB) (3.23%) | 1 |
| **Unknown** | 8,053,300 B (7.68 MiB) (96.00%) | 623 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,261 |
| **Coverage %** | **4.00%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 655 / 1,261 (51.94%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (634 · 62,528 B (61.1 KiB)) · `audio.m4a-song-table` (1 · 1,792 B (1.8 KiB)) · `gba.rom-header` (1 · 192 B) · `studio.riff-scr` (1 · 44 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0007FE70` | 422,012 B (412.1 KiB) | `7.078` bits/B | 0 |
| `0x006B9C10` | 369,908 B (361.2 KiB) | `4.022` bits/B | 0 |
| `0x003D9B30` | 302,592 B (295.5 KiB) | `1.983` bits/B | 0 |
| `0x00733558` | 278,748 B (272.2 KiB) | `4.994` bits/B | 0 |
| `0x005CA324` | 270,100 B (263.8 KiB) | `4.854` bits/B | 0 |

- **Download Asset Map:** [`AWEJ-r0-94f0c91238907564.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AWEJ-r0-94f0c91238907564.asset-map.json.gz) (75,751 B (74.0 KiB))

```sh
gzip -dk AWEJ-r0-94f0c91238907564.asset-map.json.gz && gbakit map verify rom.gba AWEJ-r0-94f0c91238907564.asset-map.json
gbakit assets export rom.gba --asset-map AWEJ-r0-94f0c91238907564.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `29` · Huffman `0x13`: `15` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `36` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `425` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x06d234`, `0x0e0632`, `0x0f1736`, `0x10a7e2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
