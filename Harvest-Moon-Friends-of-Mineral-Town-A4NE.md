# Harvest Moon - Friends of Mineral Town

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A4NE-r0-ca6cebe7211b6f26.html)** · **[Save Format Map](Harvest-Moon-Friends-of-Mineral-Town-A4NE-Save-map)**

- **Full Release Title:** Harvest Moon - Friends of Mineral Town (USA)
- **Game Code / Family:** `A4NE` / `A4N`
- **Release Key:** `A4NE-r0-ca6cebe7211b6f26`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x08102ad8)
- **Button Sequence:** `A, A, DOWN, B, R, A, L`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000404` · **ROM Table Address:** `0x08102ad8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A4NE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A4NE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A4NE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Harvest Moon - Friends of Mineral Town Save Map](Harvest-Moon-Friends-of-Mineral-Town-A4NE-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/harvest-moon-friends-of-mineral-town-a4ne/harvest-moon-friends-of-mineral-town-a4ne.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/harvest-moon-friends-of-mineral-town-a4ne/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `4` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V113`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`29,521` ASCII strings · `77` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `11` · Huffman `0x13`: `4` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `119` ROM pointer tables (`≥32` entries, `7` `≥200`) · `79` relative `u32` TOCs · `220` OAM metasprite hits · FourCC archives: `RIFF`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0d077c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d0784`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x0d0a48`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d0904`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x0d09c8`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d0788`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x0d07f8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x6b0c80`, `0x6b5e90`, `0x6bc614`, `0x758a1a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
