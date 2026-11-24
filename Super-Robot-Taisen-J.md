# Super Robot Taisen J

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B6JJ-r0-a6d5e22f0e937865.html)**

- **Full Release Title:** Super Robot Taisen J (Japan)
- **Game Code / Family:** `B6JJ` / `B6J`
- **Release Key:** `B6JJ-r0-a6d5e22f0e937865`
- **Engine / SDK Community:** `comm-010`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B6JJ-r0-a6d5e22f0e937865-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08094ba8)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN, RIGHT, LEFT, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000012` · **ROM Table Address:** `0x08094ba8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B6JJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B6JJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B6JJ_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH512_V131`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x9d8b60`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x2a1dec`, `0x2a8cc2`, `0x2ae77c`, `0x2b6458`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
