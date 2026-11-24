# Fire Emblem - Fuuin no Tsurugi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AFEJ-r0-e62288883544705b.html)**

- **Full Release Title:** Fire Emblem - Fuuin no Tsurugi (Japan)
- **Game Code / Family:** `AFEJ` / `AFE`
- **Release Key:** `AFEJ-r0-e62288883544705b`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x081c9ef4)
- **Button Sequence:** `START, RIGHT, LEFT, UP, RIGHT, LEFT, LEFT, UP, START, START, RIGHT, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03001C09` · **ROM Table Address:** `0x081c9ef4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AFEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AFEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AFEJ_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`1` ASCII strings · `17` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `41` · LZ77 `0x11/12`: `54` · Huffman `0x13`: `16` · RLE `0x14/15`: `32`
- **Scene & Packaging Footprint:** `72` ROM pointer tables (`≥32` entries, `2` `≥200`) · `9` relative `u32` TOCs · `160` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x035138`, `0x035184`, `0x0351b8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x035598`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x1154a4`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x1785e0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a8d5e`, `0x116d90`, `0x165240`, `0x169d38`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
