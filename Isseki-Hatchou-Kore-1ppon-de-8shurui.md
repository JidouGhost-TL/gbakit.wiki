# Isseki Hatchou - Kore 1ppon de 8shurui!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AIEJ-r0-f8d2857075b2de7b.html)** · **[Save Format Map](Isseki-Hatchou-Kore-1ppon-de-8shurui-Save-map)**

- **Full Release Title:** Isseki Hatchou - Kore 1ppon de 8shurui! (Japan)
- **Game Code / Family:** `AIEJ` / `AIE`
- **Release Key:** `AIEJ-r0-f8d2857075b2de7b`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/AIEJ-r0-f8d2857075b2de7b-boot.png) ![Loaded](screenshots/AIEJ-r0-f8d2857075b2de7b-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080f32b8)
- **Button Sequence:** `A, B, SELECT, START, B, SELECT, START, RIGHT, SELECT, START, RIGHT, LEFT, START, RIGHT, LEFT, UP`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x0300194C` · **ROM Table Address:** `0x080f32b8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AIEJ
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/AIEJ_control.png) | ![After (Cheat Reaction)](screenshots/cheats/AIEJ_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Isseki Hatchou - Kore 1ppon de 8shurui! Save Map](Isseki-Hatchou-Kore-1ppon-de-8shurui-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/isseki-hatchou-kore-1ppon-de-8shurui/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `660` · RLE (`0x30`): `0` · Compressed Pointer Tables: `7` · SDK Save Tags: `SRAM_V112`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `33` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `18` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `23` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `130` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0043a8`, `0x004408`, `0x0047d4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0044c8`, `0x00452c`, `0x004598`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0063f0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x006644`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04bc9a`, `0x05dc98`, `0x0a992e`, `0x0ab998`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
