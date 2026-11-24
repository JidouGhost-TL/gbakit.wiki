# Tiny Toon Adventures - Wacky Stackers

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AWSE-r0-f8d9603ab28d4f9f.html)**

- **Full Release Title:** Tiny Toon Adventures - Wacky Stackers (USA)
- **Game Code / Family:** `AWSE` / `AWS`
- **Release Key:** `AWSE-r0-f8d9603ab28d4f9f`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AWSE-r0-f8d9603ab28d4f9f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08022510)
- **Button Sequence:** `UP, UP, UP, LEFT, RIGHT, START, SELECT, B, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030001FC` · **ROM Table Address:** `0x08022510`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AWSE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AWSE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AWSE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`11` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `13` · Huffman `0x13`: `7` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `2` `≥200`) · `2` relative `u32` TOCs · `262` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00a870`, `0x012f00`, `0x013034` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0002dc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x057fc2`, `0x089080`, `0x099dc6`, `0x2f476a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
