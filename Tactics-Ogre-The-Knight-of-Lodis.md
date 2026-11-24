# Tactics Ogre - The Knight of Lodis

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATOE-r0-c5b439c2530331f3.html)** · **[Save Format Map](Tactics-Ogre-The-Knight-of-Lodis-Save-map)**

- **Full Release Title:** Tactics Ogre - The Knight of Lodis (USA)
- **Game Code / Family:** `ATOE` / `ATO`
- **Release Key:** `ATOE-r0-c5b439c2530331f3`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ATOE-r0-c5b439c2530331f3-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0860dcf2)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, R, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x0860dcf2`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATOE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ATOE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ATOE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tactics Ogre - The Knight of Lodis Save Map](Tactics-Ogre-The-Knight-of-Lodis-Save-map)**.

- **Sample Save File:** [Download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tactics-ogre-the-knight-of-lodis/tactics-ogre-the-knight-of-lodis.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tactics-ogre-the-knight-of-lodis/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `1` · **Caller Chains:** `0` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `69` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `FLASH_V126`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0054ec`, `0x0060d0`, `0x0062a8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1655a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x177fce`, `0x18118a`, `0x19414c`, `0x2090f2`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
