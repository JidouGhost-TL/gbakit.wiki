# Tokyo Xtreme Racer Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BTZE-r0-fd9542217ea2f00c.html)**

- **Full Release Title:** Tokyo Xtreme Racer Advance (USA)
- **Game Code / Family:** `BTZE` / `BTZ`
- **Release Key:** `BTZE-r0-fd9542217ea2f00c`
- **Engine / SDK Community:** `comm-026`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BTZE-r0-fd9542217ea2f00c-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c1284)
- **Button Sequence:** `LEFT, A, DOWN, B, UP, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03007427` · **ROM Table Address:** `0x083c1284`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BTZE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`94` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `254` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0147cc`, `0x01495c`, `0x014b20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x014b18`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
