# Breath of Fire

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ABFE-r0-3289aec193497c86.html)** · **[Save Format Map](Breath-of-Fire-Save-map)**

- **Full Release Title:** Breath of Fire (USA)
- **Game Code / Family:** `ABFE` / `ABF`
- **Release Key:** `ABFE-r0-3289aec193497c86`
- **Engine / SDK Community:** `comm-067`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ABFE-r0-3289aec193497c86-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Bonus Sound Test & Music Player Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, SELECT, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000100`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and bonus sound test unlocked in VRAM & RAM

```sh
gbakit cheat verify ABFE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ABFE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ABFE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Breath of Fire Save Map](Breath-of-Fire-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/breath-of-fire/breath-of-fire.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/breath-of-fire/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `1` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 1-byte charmap (base 'A' = 0x48) (`43` ASCII strings · `9` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `2` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `64` ROM pointer tables (`≥32` entries, `14` `≥200`) · `0` relative `u32` TOCs · `185` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09b980`, `0x09dcac`, `0x09df24` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09df1c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
