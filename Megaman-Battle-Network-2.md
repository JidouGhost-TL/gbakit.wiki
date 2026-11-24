# Megaman - Battle Network 2

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AE2E-r0-61a8324c5179f0f8.html)**

- **Full Release Title:** Megaman - Battle Network 2 (USA)
- **Game Code / Family:** `AE2E` / `AE2`
- **Release Key:** `AE2E-r0-61a8324c5179f0f8`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080e1e1c)
- **Button Sequence:** `SELECT, L, L, R, SELECT, SELECT, R, R, R, B, SELECT, DOWN, DOWN, R, A, START`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002243` · **ROM Table Address:** `0x080e1e1c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AE2E
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AE2E_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AE2E_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0xb) (`3` ASCII strings · `11` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `14` · Huffman `0x13`: `9` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `62` ROM pointer tables (`≥32` entries, `4` `≥200`) · `14` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002b2c`, `0x02b5cc`, `0x0e5a68` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x1e6ab0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0579bc`, `0x16e010`, `0x17c88c`, `0x17df5c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
