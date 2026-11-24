# Need for Speed - Underground

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BNSE-r0-53817aec76a623dc.html)**

- **Full Release Title:** Need for Speed - Underground (USA, Europe) (En,Fr,De,It)
- **Game Code / Family:** `BNSE` / `BNS`
- **Release Key:** `BNSE-r0-53817aec76a623dc`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BNSE-r0-53817aec76a623dc-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** All Cars / Unlimited Nitro Combo
- **Button Sequence:** `L, R, L, R, DOWN, UP, A, B`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02008000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Engine rev audio chime and all circuit cars unlocked in garage

```sh
gbakit cheat verify BNSE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BNSE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BNSE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`111` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `1` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `2` `≥200`) · `12` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0254f8`, `0x025640`, `0x0256e8` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x026410`, `0x0264a8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0f0c0c`, `0x0f0f2c`, `0x0f11ac`, `0x0f14cc`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
