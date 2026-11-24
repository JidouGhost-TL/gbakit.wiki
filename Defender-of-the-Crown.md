# Defender of the Crown

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADHE-r0-c4b3748c30e2a9a8.html)**

- **Full Release Title:** Defender of the Crown (USA)
- **Game Code / Family:** `ADHE` / `ADH`
- **Release Key:** `ADHE-r0-c4b3748c30e2a9a8`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ADHE-r0-c4b3748c30e2a9a8-boot.png) ![Loaded](screenshots/ADHE-r0-c4b3748c30e2a9a8-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08089594)
- **Button Sequence:** `A, RIGHT, LEFT, START, B, B`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007D9C` · **ROM Table Address:** `0x08089594`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify ADHE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4` · RLE (`0x30`): `1` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`219` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `1` `≥200`) · `30` relative `u32` TOCs · `452` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a27b2`, `0x3adb16`, `0x3b4620`, `0x3ca8be`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
