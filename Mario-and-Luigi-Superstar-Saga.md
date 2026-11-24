# Mario & Luigi - Superstar Saga

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A88E-r0-af9066e7eacdab91.html)** · **[Save Format Map](Mario-and-Luigi-Superstar-Saga-Save-map)**

- **Full Release Title:** Mario & Luigi - Superstar Saga (USA)
- **Game Code / Family:** `A88E` / `A88`
- **Release Key:** `A88E-r0-af9066e7eacdab91`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Extra Mini-Game & Sound Player Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001400`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and extra mini-game / sound player unlocked in RAM & VRAM

```sh
gbakit cheat verify A88E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A88E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A88E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Mario & Luigi - Superstar Saga Save Map](Mario-and-Luigi-Superstar-Saga-Save-map)**.

- **Sample Save File:** [Download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-and-luigi-superstar-saga/mario-and-luigi-superstar-saga.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-and-luigi-superstar-saga/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `4` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x019e20`, `0x019f08`, `0x019f58` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01a78c`, `0x01a800`, `0x01a874`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x123ec8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x124360`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x34af88`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x66cad4`, `0xf6f326`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
