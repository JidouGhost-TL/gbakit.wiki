# Spider-Man - Mysterio's Menace

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASEE-r0-009d1f54f5c25b88.html)**

- **Full Release Title:** Spider-Man - Mysterio's Menace (USA, Europe)
- **Game Code / Family:** `ASEE` / `ASE`
- **Release Key:** `ASEE-r0-009d1f54f5c25b88`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ASEE-r0-009d1f54f5c25b88-boot.png)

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

- **BIOS Compression & Tags:** LZ77 (`0x10`): `115` · RLE (`0x30`): `4` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`303` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `3` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `42` ROM pointer tables (`≥32` entries, `1` `≥200`) · `113` relative `u32` TOCs · `520` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Vowel-Free Alphabet Encoded (`vowelfree_alphabet_encoded`)
- **Detected Vowel-Free Alphabet:** `BCDFGHJKLMNPQRSTVWXYZ0123456789-` @ `0x4b86f0`
- **Password UI Strings:** `password`
- **Verified Deep Dive (Vicarious Visions / Activision):** `algorithmic_bitpacked_vowelfree_base32`
- **Verified Format:** 5-char · 5 bits/char · 25-bit payload
- **Verified ROM Offsets:** Alphabet @ `0x4b86f0` (`BCDFGHJKLMNPQRSTVWXYZ0123456789-`)

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x37bde6`, `0x3c21f4`, `0x3fba92`, `0x497f04`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
