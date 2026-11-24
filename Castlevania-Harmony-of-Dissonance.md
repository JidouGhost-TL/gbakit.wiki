# Castlevania - Harmony of Dissonance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ACHE-r0-85e0a40de22783ba.html)**

- **Full Release Title:** Castlevania - Harmony of Dissonance (USA)
- **Game Code / Family:** `ACHE` / `ACH`
- **Release Key:** `ACHE-r0-85e0a40de22783ba`
- **Engine / SDK Community:** `comm-048`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Boss Rush Mode & Extra Modes Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000020`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and Boss Rush / extra modes unlocked in VRAM & RAM

```sh
gbakit cheat verify ACHE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ACHE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ACHE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `703` · RLE (`0x30`): `0` · Compressed Pointer Tables: `1` · SDK Save Tags: `SRAM_F_V102`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`6` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `10` · Huffman `0x13`: `6` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `25` ROM pointer tables (`≥32` entries, `2` `≥200`) · `3` relative `u32` TOCs · `204` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1bd874`, `0x1f69d2`, `0x22351e`, `0x39fc1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
