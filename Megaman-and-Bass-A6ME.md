# Megaman & Bass

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A6ME-r0-96342a2c24a7b90d.html)**

- **Full Release Title:** Megaman & Bass (USA) (Virtual Console)
- **Game Code / Family:** `A6ME` / `A6M`
- **Release Key:** `A6ME-r0-96342a2c24a7b90d`
- **Engine / SDK Community:** `comm-062`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Live VRAM Tiles](screenshots/A6ME-r0-96342a2c24a7b90d-vram.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x084f20cc)
- **Button Sequence:** `B, START, DOWN, A, SELECT, START, DOWN, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E9D` · **ROM Table Address:** `0x084f20cc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A6ME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A6ME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A6ME_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `671` non-zero tiles · `22` active palettes · VRAM ROM matches: `29/80` · PRAM ROM matches: `0/3`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`326` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `24` · Huffman `0x13`: `8` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `63` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `216` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x162808`, `0x19cbc0`, `0x1a1504`, `0x1a5f7a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
