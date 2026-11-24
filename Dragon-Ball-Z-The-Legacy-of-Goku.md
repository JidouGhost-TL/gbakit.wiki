# Dragon Ball Z - The Legacy of Goku

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALGE-r0-3ba9919e26704b0f.html)**

- **Full Release Title:** Dragon Ball Z - The Legacy of Goku (USA)
- **Game Code / Family:** `ALGE` / `ALG`
- **Release Key:** `ALGE-r0-3ba9919e26704b0f`
- **Engine / SDK Community:** `comm-024`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALGE-r0-3ba9919e26704b0f-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 2), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Invincibility / Max Ki Energy Combo
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, B, A`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x02001814`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Dragon Ball power-up sound chime and Goku invincibility aura active

```sh
gbakit cheat verify ALGE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/ALGE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/ALGE_reaction.png) |

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `14` · RLE (`0x30`): `3` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`640` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `3` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `31` ROM pointer tables (`≥32` entries, `3` `≥200`) · `2` relative `u32` TOCs · `339` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x173240`, `0x1841bc`, `0x184a22`, `0x184df0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
