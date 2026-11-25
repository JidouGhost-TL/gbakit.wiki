# 2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BRSP-r0-e29dfc72286dae6d.html)**

- **Full Release Title:** 2 Games in 1 - Rugrats - Go Wild + SpongeBob SquarePants - SuperSponge (Europe)
- **Game Code / Family:** `BRSP` / `BRS`
- **Release Key:** `BRSP-r0-e29dfc72286dae6d`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BRSP-r0-e29dfc72286dae6d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x0804a77c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000001` · **ROM Table Address:** `0x0804a77c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BRSP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BRSP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BRSP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `26` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`322` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `5` `≥200`) · `27` relative `u32` TOCs · `493` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet + Static Password Table (`vowelfree_alpha_and_static_table`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x49bf4`
- **Static Password Table(s):** `0x41f264`
- **Password UI Strings:** `enter a password`, `enter password`, `invalid password`, `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2fda12`, `0x2fdf00`, `0x2fe06a`, `0x2fe74e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
