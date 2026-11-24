# Tennis no Ouji-sama - Genius Boys Academy

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ATIJ-r0-e5bc9daaa8e74f1a.html)**

- **Full Release Title:** Tennis no Ouji-sama - Genius Boys Academy (Japan)
- **Game Code / Family:** `ATIJ` / `ATI`
- **Release Key:** `ATIJ-r0-e5bc9daaa8e74f1a`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ATIJ-r0-e5bc9daaa8e74f1a-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0823596c)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03004CD4` · **ROM Table Address:** `0x0823596c`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ATIJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `98` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `FLASH_V126`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `110` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `20` ROM pointer tables (`≥32` entries, `0` `≥200`) · `27` relative `u32` TOCs · `192` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0005bc`, `0x00063c`, `0x000668` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000b04`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x037b2c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0541cc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x333ac2`, `0x33ffe8`, `0x35b4ba`, `0x3908da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
