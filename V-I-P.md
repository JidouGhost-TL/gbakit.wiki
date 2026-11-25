# V.I.P.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AVPP-r0-d71817446f40cf52.html)**

- **Full Release Title:** V.I.P. (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `AVPP` / `AVP`
- **Release Key:** `AVPP-r0-d71817446f40cf52`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AVPP-r0-d71817446f40cf52-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08190768)
- **Button Sequence:** `START, A, B, SELECT, RIGHT, LEFT, UP, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300261E` · **ROM Table Address:** `0x08190768`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AVPP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AVPP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AVPP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1500` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`640` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `3` · Huffman `0x13`: `2` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `1` `≥200`) · `7` relative `u32` TOCs · `683` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `bad password`, `password`, `contrase%a`, `contraseña`, `mot de passe`, `passwort`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07d976`, `0x339a58`, `0x33aa12`, `0x3729f8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
