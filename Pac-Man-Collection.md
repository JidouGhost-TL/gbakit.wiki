# Pac-Man Collection

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/APCE-r0-87eb602a50fc80f2.html)**

- **Full Release Title:** Pac-Man Collection (USA)
- **Game Code / Family:** `APCE` / `APC`
- **Release Key:** `APCE-r0-87eb602a50fc80f2`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806d272)
- **Button Sequence:** `A, SELECT, RIGHT, UP, START, RIGHT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002A78` · **ROM Table Address:** `0x0806d272`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify APCE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/APCE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/APCE_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a1afe`, `0x0a3402`, `0x1c9dba`, `0x331e68`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
