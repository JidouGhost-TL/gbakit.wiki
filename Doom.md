# Doom

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADME-r0-f5f4f0aac6c1884e.html)**

- **Full Release Title:** Doom (USA, Europe)
- **Game Code / Family:** `ADME` / `ADM`
- **Release Key:** `ADME-r0-f5f4f0aac6c1884e`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ADME-r0-f5f4f0aac6c1884e-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Invulnerability (God Mode) / All Weapons Combo
- **Button Sequence:** `UP, DOWN, RIGHT, LEFT, L, R, START, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Screen border color flash and God Mode / All Weapons enabled

```sh
gbakit cheat verify ADME
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ADME_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ADME_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x093208`, `0x0932e0`, `0x093344` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0932d8`, `0x463874`, `0x46a0b4`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39eb10`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x39ee3c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
