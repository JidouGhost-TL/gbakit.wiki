# 3 Games in One! - Super Breakout + Millipede + Lunar Lander

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B62E-r0-c0ffe65ffa6c612c.html)**

- **Full Release Title:** 3 Games in One! - Super Breakout + Millipede + Lunar Lander (USA)
- **Game Code / Family:** `B62E` / `B62`
- **Release Key:** `B62E-r0-c0ffe65ffa6c612c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B62E-r0-c0ffe65ffa6c612c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080f6cf8)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x030013B1` · **ROM Table Address:** `0x080f6cf8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B62E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B62E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B62E_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`2` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `8` · LZ77 `0x11/12`: `8` · Huffman `0x13`: `10` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `4` ROM pointer tables (`≥32` entries, `1` `≥200`) · `15` relative `u32` TOCs · `56` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.
