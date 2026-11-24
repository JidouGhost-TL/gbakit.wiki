# Megaman - Battle Network 3 - Blue Version

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3XE-r0-8c6767788f99dc9e.html)**

- **Full Release Title:** Megaman - Battle Network 3 - Blue Version (USA)
- **Game Code / Family:** `A3XE` / `A3X`
- **Release Key:** `A3XE-r0-8c6767788f99dc9e`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0803c35c)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002240` · **ROM Table Address:** `0x0803c35c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A3XE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A3XE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A3XE_reaction.png) |

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003550`, `0x011c40`, `0x03e880` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x23729c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02def4`, `0x02df14`, `0x19b198`, `0x19f17c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
