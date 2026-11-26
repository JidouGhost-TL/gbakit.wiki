# Power Pro Kun Pocket 1, 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B8PJ-r0-6e5830a7c3855462.html)** · **[Save Format Map](Power-Pro-Kun-Pocket-1-2-Save-map)**

- **Full Release Title:** Power Pro Kun Pocket 1, 2 (Japan)
- **Game Code / Family:** `B8PJ` / `B8P`
- **Release Key:** `B8PJ-r0-6e5830a7c3855462`
- **Engine / SDK Community:** `comm-030`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B8PJ-r0-6e5830a7c3855462-boot.png) ![Loaded](screenshots/B8PJ-r0-6e5830a7c3855462-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08551042)
- **Button Sequence:** `DOWN, LEFT, UP, RIGHT, A, B, UP, RIGHT, DOWN, LEFT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000000` · **ROM Table Address:** `0x08551042`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B8PJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B8PJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B8PJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Power Pro Kun Pocket 1, 2 Save Map](Power-Pro-Kun-Pocket-1-2-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/power-pro-kun-pocket-1-2/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 115,552 B (112.8 KiB) (1.38%) | 1,746 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 29,780 B (29.1 KiB) (0.36%) | 1 |
| **Unknown** | 8,243,276 B (7.86 MiB) (98.27%) | 1,380 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,127 |
| **Coverage %** | **1.73%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,878 / 3,127 (60.06%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,745 · 115,360 B (112.7 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00623458` | 1,922,900 B (1.83 MiB) | `7.144` bits/B | 0 |
| `0x00241098` | 530,556 B (518.1 KiB) | `6.628` bits/B | 0 |
| `0x002DFC68` | 429,696 B (419.6 KiB) | `6.593` bits/B | 0 |
| `0x003C7644` | 407,976 B (398.4 KiB) | `6.462` bits/B | 0 |
| `0x00449384` | 192,192 B (187.7 KiB) | `4.304` bits/B | 0 |

- **Download Asset Map:** [`B8PJ-r0-6e5830a7c3855462.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B8PJ-r0-6e5830a7c3855462.asset-map.json.gz) (190,229 B (185.8 KiB))

```sh
gzip -dk B8PJ-r0-6e5830a7c3855462.asset-map.json.gz && gbakit map verify rom.gba B8PJ-r0-6e5830a7c3855462.asset-map.json
gbakit assets export rom.gba --asset-map B8PJ-r0-6e5830a7c3855462.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings · `24` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `0` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `176` ROM pointer tables (`≥32` entries, `16` `≥200`) · `11` relative `u32` TOCs · `439` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005ff8`, `0x00601c`, `0x00607c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0064f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x726a44`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x726318`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x726ba0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x485c20`, `0x769e98`, `0x7b3b48`, `0x7d95d8` · ARM SWI 0x25 (`0xEF000025`): `0x241ed0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
