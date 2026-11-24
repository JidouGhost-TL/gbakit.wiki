# Robotech - The Macross Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARBE-r0-07e2ac34326977a7.html)**

- **Full Release Title:** Robotech - The Macross Saga (USA, Europe) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ARBE` / `ARB`
- **Release Key:** `ARBE-r0-07e2ac34326977a7`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ARBE-r0-07e2ac34326977a7-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08439218)
- **Button Sequence:** `DOWN, A, SELECT, B, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03007E98` · **ROM Table Address:** `0x08439218`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ARBE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ARBE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ARBE_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002878`, `0x0405d4`, `0x04060c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x040968`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
