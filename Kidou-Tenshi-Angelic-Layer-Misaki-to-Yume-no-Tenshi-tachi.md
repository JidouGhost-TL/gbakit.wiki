# Kidou Tenshi Angelic Layer - Misaki to Yume no Tenshi-tachi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AALJ-r0-189fac5bc0950488.html)**

- **Full Release Title:** Kidou Tenshi Angelic Layer - Misaki to Yume no Tenshi-tachi (Japan)
- **Game Code / Family:** `AALJ` / `AAL`
- **Release Key:** `AALJ-r0-189fac5bc0950488`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AALJ-r0-189fac5bc0950488-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 1), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Secret Gallery & Sound Test Unlock
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002200`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Secret gallery and sound test unlocked; visual update and IWRAM state transition

```sh
gbakit cheat verify AALJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AALJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AALJ_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `5` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `4` `≥200`) · `0` relative `u32` TOCs · `58` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0134d0`, `0x01381c`, `0x013898` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x013c2c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0fb5d0`, `0x1a9712`, `0x1cd17a`, `0x1e4c70`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
