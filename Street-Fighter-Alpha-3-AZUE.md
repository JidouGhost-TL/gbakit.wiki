# Street Fighter Alpha 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZUE-r0-9b2170fc6b440a7c.html)**

- **Full Release Title:** Street Fighter Alpha 3 (USA)
- **Game Code / Family:** `AZUE` / `AZU`
- **Release Key:** `AZUE-r0-9b2170fc6b440a7c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Character Unlock (Guile) / Survival Mode
- **Button Sequence:** `UP, L, DOWN, DOWN, A, RIGHT, RIGHT, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000100`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Voice announcement chime and secret fighter slot unlocked on character select

```sh
gbakit cheat verify AZIE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AZIE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AZIE_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`22` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `28` · LZ77 `0x11/12`: `32` · Huffman `0x13`: `6` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `88` ROM pointer tables (`≥32` entries, `2` `≥200`) · `6` relative `u32` TOCs · `82` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0d7ce8`, `0x0d7e0c`, `0x0d7ef4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0d81d8`, `0x1433c4`, `0x15b7d8`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x142d14`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1503b0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x194448`, `0x1bb808`, `0x1d366e`, `0x1d973c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
