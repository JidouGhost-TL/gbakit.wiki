# Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BG2J-r0-a65353d79f9e4025.html)**

- **Full Release Title:** Kessaku Sen! - Ganbare Goemon 1, 2 - Yuki Hime to Magginesu (Japan)
- **Game Code / Family:** `BG2J` / `BG2`
- **Release Key:** `BG2J-r0-a65353d79f9e4025`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BG2J-r0-a65353d79f9e4025-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x081561fc)
- **Button Sequence:** `B, A, UP, DOWN, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03004170` · **ROM Table Address:** `0x081561fc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BG2J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BG2J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BG2J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `961` · RLE (`0x30`): `0` · Compressed Pointer Tables: `16` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,253` ASCII strings · `10` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `18` · Huffman `0x13`: `6` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `75` ROM pointer tables (`≥32` entries, `11` `≥200`) · `4` relative `u32` TOCs · `442` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4c7a44`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x19f1e4`, `0x1a1c64`, `0x1b19fa`, `0x1b7f8c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
