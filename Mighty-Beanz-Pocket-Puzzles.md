# Mighty Beanz - Pocket Puzzles

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMBE-r0-004d2bf5b7cecb6d.html)**

- **Full Release Title:** Mighty Beanz - Pocket Puzzles (USA)
- **Game Code / Family:** `BMBE` / `BMB`
- **Release Key:** `BMBE-r0-004d2bf5b7cecb6d`
- **Engine / SDK Community:** `comm-007`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BMBE-r0-004d2bf5b7cecb6d-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x083f53a0)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000210` · **ROM Table Address:** `0x083f53a0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BMBE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BMBE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BMBE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00cf54`, `0x00d114`, `0x00d17c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00d518`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
