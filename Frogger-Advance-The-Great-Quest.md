# Frogger Advance - The Great Quest

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFQE-r0-6fae7c351e2733f1.html)**

- **Full Release Title:** Frogger Advance - The Great Quest (USA)
- **Game Code / Family:** `AFQE` / `AFQ`
- **Release Key:** `AFQE-r0-6fae7c351e2733f1`
- **Engine / SDK Community:** `comm-008`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AFQE-r0-6fae7c351e2733f1-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Levels Unlocked & Invulnerability
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02003800`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Chime sound and level select screen unlocked

```sh
gbakit cheat verify AFQE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFQE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFQE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `25` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b3d92`, `0x0b3da2`, `0x0b3e6a`, `0x0b3e72`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
