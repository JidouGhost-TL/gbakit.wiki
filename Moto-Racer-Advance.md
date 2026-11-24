# Moto Racer Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A9ME-r0-2d389319f9e4edd6.html)**

- **Full Release Title:** Moto Racer Advance (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `A9ME` / `A9M`
- **Release Key:** `A9ME-r0-2d389319f9e4edd6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/A9ME-r0-2d389319f9e4edd6-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0801c8a0)
- **Button Sequence:** `DOWN, A, A, UP, B, B, DOWN, B, A, UP, A, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000E29` · **ROM Table Address:** `0x0801c8a0`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A9ME
```

## Assets, Graphics & Audio


## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`32` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `61` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `23` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `2` ROM pointer tables (`≥32` entries, `0` `≥200`) · `138` relative `u32` TOCs · `112` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0375ca`, `0x0384b4`, `0x03a1ac`, `0x03b738`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
