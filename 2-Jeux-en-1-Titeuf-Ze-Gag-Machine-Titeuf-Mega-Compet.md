# 2 Jeux en 1 - Titeuf - Ze Gag Machine + Titeuf - Mega Compet

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BT5F-r0-a3c35b4b690aeeb8.html)**

- **Full Release Title:** 2 Jeux en 1 - Titeuf - Ze Gag Machine + Titeuf - Mega Compet (France)
- **Game Code / Family:** `BT5F` / `BT5`
- **Release Key:** `BT5F-r0-a3c35b4b690aeeb8`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BT5F-r0-a3c35b4b690aeeb8-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x087d1822)
- **Button Sequence:** `L, R, A, B, LEFT, UP, RIGHT, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000000` · **ROM Table Address:** `0x087d1822`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BT5F
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `275` · RLE (`0x30`): `30` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`19` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `0` `≥200`) · `126` relative `u32` TOCs · `193` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** batteryless cartridge (`NONE`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x21060`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x312cc4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x24da54`, `0x2d9cb6`, `0x2e8d56`, `0x2fc404`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
