# Grand Theft Auto

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGTE-r0-215c574d5afbda0a.html)**

- **Full Release Title:** Grand Theft Auto (USA)
- **Game Code / Family:** `BGTE` / `BGT`
- **Release Key:** `BGTE-r0-215c574d5afbda0a`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BGTE-r0-215c574d5afbda0a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Weapon / Armor / Cash combos ($15,000 cash, full arsenal)
- **Button Sequence:** `LEFT, RIGHT, UP, DOWN, A, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02000000`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Sound chime and HUD inventory / cash counter incremented

```sh
gbakit cheat verify BGTE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/BGTE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/BGTE_reaction.png) |

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`24` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `11` · LZ77 `0x11/12`: `15` · Huffman `0x13`: `9` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `11` `≥200`) · `30` relative `u32` TOCs · `587` OAM metasprite hits · FourCC archives: `PACK`, `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x065620`, `0x066254`, `0x066280` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x06667c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1090fc`, `0x109504`, `0x242cd0`, `0x24660e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
