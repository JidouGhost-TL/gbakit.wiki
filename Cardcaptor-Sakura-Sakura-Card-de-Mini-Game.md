# Cardcaptor Sakura - Sakura Card de Mini Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BK3J-r0-82f8f7aec276d481.html)**

- **Full Release Title:** Cardcaptor Sakura - Sakura Card de Mini Game (Japan)
- **Game Code / Family:** `BK3J` / `BK3`
- **Release Key:** `BK3J-r0-82f8f7aec276d481`
- **Engine / SDK Community:** `comm-034`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BK3J-r0-82f8f7aec276d481-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0803bc84)
- **Button Sequence:** `A, B, LEFT, UP, DOWN, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007768` · **ROM Table Address:** `0x0803bc84`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BK3J
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BK3J_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BK3J_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `2` · RLE `0x14/15`: `26`
- **Scene & Packaging Footprint:** `14` ROM pointer tables (`≥32` entries, `0` `≥200`) · `1` relative `u32` TOCs · `198` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002b3c`, `0x002ba0`, `0x002bd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002f4c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00a860`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x00f86c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x061f90`, `0x07f306`, `0x2054fc`, `0x205500`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
