# Neoromance Game - Harukanaru Toki no Naka de

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ARNJ-r0-2e1893a8adbad391.html)**

- **Full Release Title:** Neoromance Game - Harukanaru Toki no Naka de (Japan)
- **Game Code / Family:** `ARNJ` / `ARN`
- **Release Key:** `ARNJ-r0-2e1893a8adbad391`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/ARNJ-r0-2e1893a8adbad391-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0805d668)
- **Button Sequence:** `R, R, A, A, DOWN, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007C88` · **ROM Table Address:** `0x0805d668`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ARNJ
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1906` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`190` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `13` · RLE `0x14/15`: `29`
- **Scene & Packaging Footprint:** `19` ROM pointer tables (`≥32` entries, `6` `≥200`) · `4` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x001b20`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cf358`, `0x116086`, `0x116292`, `0x13daac`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
