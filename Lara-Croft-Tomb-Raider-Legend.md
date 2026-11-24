# Lara Croft Tomb Raider - Legend

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BL8E-r0-6b7bececb3a290ff.html)** · **[Save Format Map](Lara-Croft-Tomb-Raider-Legend-Save-map)**

- **Full Release Title:** Lara Croft Tomb Raider - Legend (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BL8E` / `BL8`
- **Release Key:** `BL8E-r0-6b7bececb3a290ff`
- **Engine / SDK Community:** `comm-025`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BL8E-r0-6b7bececb3a290ff-boot.png) ![Loaded](screenshots/BL8E-r0-6b7bececb3a290ff-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0827ecfc)
- **Button Sequence:** `B, R, B, A, DOWN, DOWN, A, B, DOWN, R, UP, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000140` · **ROM Table Address:** `0x0827ecfc`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BL8E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BL8E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BL8E_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lara Croft Tomb Raider - Legend Save Map](Lara-Croft-Tomb-Raider-Legend-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lara-croft-tomb-raider-legend/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x096b4c`, `0x0e8d20`, `0x0e940e`, `0x0fbe9e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
