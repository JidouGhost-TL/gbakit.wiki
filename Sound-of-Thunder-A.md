# Sound of Thunder, A

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3QE-r0-bcfcf623a1addb0f.html)**

- **Full Release Title:** Sound of Thunder, A (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A3QE` / `A3Q`
- **Release Key:** `A3QE-r0-bcfcf623a1addb0f`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/A3QE-r0-bcfcf623a1addb0f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080642d0)
- **Button Sequence:** `A, A, R, R, L, L, B, A, UP, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002190` · **ROM Table Address:** `0x080642d0`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A3QE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A3QE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A3QE_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x004314`, `0x004420`, `0x004530` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0045c8`, `0x00462c`, `0x0071c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x6a742c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0296ea`, `0x65a408`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
