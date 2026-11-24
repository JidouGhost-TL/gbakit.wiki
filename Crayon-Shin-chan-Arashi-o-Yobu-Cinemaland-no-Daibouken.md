# Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BKCJ-r0-68398055267634e5.html)**

- **Full Release Title:** Crayon Shin-chan - Arashi o Yobu Cinemaland no Daibouken! (Japan)
- **Game Code / Family:** `BKCJ` / `BKC`
- **Release Key:** `BKCJ-r0-68398055267634e5`
- **Engine / SDK Community:** `comm-021`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BKCJ-r0-68398055267634e5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x084a4eb4)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, B, A, R, L, UP, DOWN, LEFT, RIGHT, B, A, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030029BA` · **ROM Table Address:** `0x084a4eb4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BKCJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BKCJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BKCJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `142` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x001750`, `0x00185c`, `0x001920` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001374`, `0x001c9c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x165c62`, `0x2ab330`, `0x310a06`, `0x372d1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
