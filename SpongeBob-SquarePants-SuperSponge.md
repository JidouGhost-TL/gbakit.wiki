# SpongeBob SquarePants - SuperSponge

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASPE-r0-e4e37b9b4213ffd3.html)**

- **Full Release Title:** SpongeBob SquarePants - SuperSponge (USA, Europe)
- **Game Code / Family:** `ASPE` / `ASP`
- **Release Key:** `ASPE-r0-e4e37b9b4213ffd3`
- **Engine / SDK Community:** `comm-044`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASPE-r0-e4e37b9b4213ffd3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Level Select / All Suits Unlocked
- **Button Sequence:** `RIGHT, RIGHT, LEFT, LEFT, UP, DOWN, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02002000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Web-shooter sound effect and Level Select menu displayed

```sh
gbakit cheat verify ASPE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASPE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASPE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `53` · RLE (`0x30`): `26` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`126` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `7` · RLE `0x14/15`: `4`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `133` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet + Static Password Table (`vowelfree_alpha_and_static_table`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ` @ `0x2769c8`
- **Static Password Table(s):** `0x1f264`
- **Password UI Strings:** `enter a password`, `invalid password`, `password`
- **Verified Deep Dive (Climax / THQ):** `static_lookup_table_vowelfree`
- **Verified Format:** 4-char · 20 entries (stride 8 B)
- **Verified ROM Offsets:** Static Table @ `0x01f264` (e.g. `WMBT`, `JRST`, `PYHS`, `LKKV`, `CNXK`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x03a712`, `0x03ae82`, `0x054c4e`, `0x29963e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
