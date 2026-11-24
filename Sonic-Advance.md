# Sonic Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASOE-r0-afc29e3325baf68a.html)**

- **Full Release Title:** Sonic Advance (USA) (En,Ja)
- **Game Code / Family:** `ASOE` / `ASO`
- **Release Key:** `ASOE-r0-afc29e3325baf68a`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ASOE-r0-afc29e3325baf68a-boot.png) ![Loaded](screenshots/ASOE-r0-afc29e3325baf68a-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Tiny Chao Garden Bonus Combo (999 rings)
- **Button Sequence:** `UP, RIGHT, DOWN, LEFT, RIGHT, UP, LEFT, DOWN`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Ring pickup chime and 999 bonus rings added to Tiny Chao Garden

```sh
gbakit cheat verify ASNE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ASNE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ASNE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `57` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH_V126`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x006d74`, `0x007100`, `0x007180` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00727c`, `0x0072e0`, `0x007350`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0997f6`, `0x41c62e`, `0x4a6a48`, `0x57fe8a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
