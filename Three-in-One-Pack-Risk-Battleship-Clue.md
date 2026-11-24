# Three-in-One Pack - Risk + Battleship + Clue

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B66E-r0-5bfe969143d0fe20.html)**

- **Full Release Title:** Three-in-One Pack - Risk + Battleship + Clue (USA)
- **Game Code / Family:** `B66E` / `B66`
- **Release Key:** `B66E-r0-5bfe969143d0fe20`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B66E-r0-5bfe969143d0fe20-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08260804)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030027B1` · **ROM Table Address:** `0x08260804`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B66E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B66E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B66E_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x01f9ea`, `0x1d89de`, `0x278d66`, `0x29b612`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
