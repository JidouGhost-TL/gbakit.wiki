# Charlotte's Web

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCJE-r0-6536f6cd411f99d7.html)**

- **Full Release Title:** Charlotte's Web (USA) (En,Fr,De,Es,It)
- **Game Code / Family:** `BCJE` / `BCJ`
- **Release Key:** `BCJE-r0-6536f6cd411f99d7`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BCJE-r0-6536f6cd411f99d7-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08e5f918)
- **Button Sequence:** `SELECT, LEFT, R, L, UP, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000050` · **ROM Table Address:** `0x08e5f918`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BCJE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `8384` · RLE (`0x30`): `0` · Compressed Pointer Tables: `6` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`2,033` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `16` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `99` ROM pointer tables (`≥32` entries, `18` `≥200`) · `214` relative `u32` TOCs · `335` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbee448`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0xbee674`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bd26e`, `0x178984`, `0x1ddab0`, `0x9c1f80`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
