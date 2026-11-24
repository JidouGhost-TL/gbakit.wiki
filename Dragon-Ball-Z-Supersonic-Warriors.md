# Dragon Ball Z - Supersonic Warriors

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZJE-r0-588fd0bb53541a0c.html)**

- **Full Release Title:** Dragon Ball Z - Supersonic Warriors (USA)
- **Game Code / Family:** `AZJE` / `AZJ`
- **Release Key:** `AZJE-r0-588fd0bb53541a0c`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x085dc0d0)
- **Button Sequence:** `START, RIGHT, LEFT, LEFT, R, L, LEFT, SELECT, L, L, RIGHT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000A6A` · **ROM Table Address:** `0x085dc0d0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AZJE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AZJE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AZJE_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`48` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `14` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `85` ROM pointer tables (`≥32` entries, `22` `≥200`) · `80` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0019cc`, `0x001a4c`, `0x001a78` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001dc8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0e8108`, `0x11bb3e`, `0x123e7a`, `0x127abc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
