# 2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B2AP-r0-c953d372c151d147.html)**

- **Full Release Title:** 2 in 1 - Asterix & Obelix - Bash Them All! + Asterix & Obelix XXL (Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `B2AP` / `B2A`
- **Release Key:** `B2AP-r0-c953d372c151d147`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B2AP-r0-c953d372c151d147-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080771d6)
- **Button Sequence:** `DOWN, DOWN, UP, UP, L, L, R, R, LEFT, LEFT, RIGHT, RIGHT, R, R, L, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0203E472` · **ROM Table Address:** `0x080771d6`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B2AP
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B2AP_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B2AP_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `401` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`63` ASCII strings · `1` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `0` · RLE `0x14/15`: `11`
- **Scene & Packaging Footprint:** `253` ROM pointer tables (`≥32` entries, `28` `≥200`) · `34` relative `u32` TOCs · `164` OAM metasprite hits · FourCC archives: `GBAMOD30`, `SARC`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`, `secret  
code`, `secret code`, `codice  
  segreto`, `codice segreto`, `contraseña`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x03f364`, `0x03f608`, `0x03f8d0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x03f368`, `0x03f614`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x56432c`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x564398`
- **GameCube Joybus:** RCNT mode literal `0x0000c000` (`0xC000` mode) at offset `0x564404`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x094494`, `0x334778`, `0x33ce1e`, `0x3c9b08`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
