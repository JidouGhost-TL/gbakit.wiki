# RPG Tsukuru Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8TJ-r0-ffaa9d256ea01cbd.html)** · **[Save Format Map](RPG-Tsukuru-Advance-Save-map)**

- **Full Release Title:** RPG Tsukuru Advance (Japan)
- **Game Code / Family:** `A8TJ` / `A8T`
- **Release Key:** `A8TJ-r0-ffaa9d256ea01cbd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A8TJ-r0-ffaa9d256ea01cbd-boot.png) ![Loaded](screenshots/A8TJ-r0-ffaa9d256ea01cbd-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080fc070)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT, B, SELECT, START, LEFT`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03000008` · **ROM Table Address:** `0x080fc070`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify A8TJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/A8TJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/A8TJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[RPG Tsukuru Advance Save Map](RPG-Tsukuru-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rpg-tsukuru-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `334` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `FLASH512_V130`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`32` ASCII strings · `11` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `5` · LZ77 `0x11/12`: `17` · Huffman `0x13`: `2` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `68` ROM pointer tables (`≥32` entries, `8` `≥200`) · `6` relative `u32` TOCs · `588` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x064628`, `0x0646f4`, `0x064938` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x064934`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x176dae`, `0x19abce`, `0x3756dc`, `0x79b678`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
