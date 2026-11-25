# Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGYJ-r0-039b57b95f60928c.html)**

- **Full Release Title:** Konjiki no Gashbell!! - Unare! Yuujou no Zakeru 2 (Japan)
- **Game Code / Family:** `BGYJ` / `BGY`
- **Release Key:** `BGYJ-r0-039b57b95f60928c`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGYJ-r0-039b57b95f60928c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x087d4fd4)
- **Button Sequence:** `UP, LEFT, RIGHT, DOWN, L, UP, LEFT, UP, DOWN, R, LEFT, UP, RIGHT, DOWN, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x020176A7` · **ROM Table Address:** `0x087d4fd4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BGYJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`99` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `6` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `80` ROM pointer tables (`≥32` entries, `2` `≥200`) · `38` relative `u32` TOCs · `296` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`EEPROM`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)
- **Password UI Strings:** `password`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0244b0`, `0x024644`, `0x024678` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x024914`, `0x08efe8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xc4ae8e`, `0xc87c04`, `0xc8d5b6`, `0xd0fe20`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
