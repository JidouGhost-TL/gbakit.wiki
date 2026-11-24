# Jinsei Game Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZGJ-r0-8b27ff7d24b71a02.html)**

- **Full Release Title:** Jinsei Game Advance (Japan)
- **Game Code / Family:** `AZGJ` / `AZG`
- **Release Key:** `AZGJ-r0-8b27ff7d24b71a02`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/AZGJ-r0-8b27ff7d24b71a02-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x083c7978)
- **Button Sequence:** `DOWN, A, B, SELECT, START, RIGHT, LEFT, UP, R, L`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030060A0` · **ROM Table Address:** `0x083c7978`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AZGJ
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`3` ASCII strings · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `64` · LZ77 `0x11/12`: `60` · Huffman `0x13`: `17` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `60` ROM pointer tables (`≥32` entries, `4` `≥200`) · `6` relative `u32` TOCs · `732` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00f834`, `0x04fcf4`, `0x04fd4c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x04fc14`, `0x0506ac`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0ee43e`, `0x16174a`, `0x210b5c`, `0x22017e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
