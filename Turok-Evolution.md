# Turok - Evolution

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AT4E-r0-34108df5039a2989.html)**

- **Full Release Title:** Turok - Evolution (USA)
- **Game Code / Family:** `AT4E` / `AT4`
- **Release Key:** `AT4E-r0-34108df5039a2989`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AT4E-r0-34108df5039a2989-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x085b6260)
- **Button Sequence:** `A, DOWN, UP, LEFT, RIGHT, START, SELECT, B, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030000F8` · **ROM Table Address:** `0x085b6260`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AT4E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AT4E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AT4E_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `6` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x030148`, `0x0303ec`, `0x0304b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0303e4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x4710b4`, `0x48e734`, `0x4ba4ba`, `0x4c62b8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
