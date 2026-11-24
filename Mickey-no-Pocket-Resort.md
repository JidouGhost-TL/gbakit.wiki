# Mickey no Pocket Resort

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BM4J-r0-ebc7c794f288b2dd.html)**

- **Full Release Title:** Mickey no Pocket Resort (Japan)
- **Game Code / Family:** `BM4J` / `BM4`
- **Release Key:** `BM4J-r0-ebc7c794f288b2dd`
- **Engine / SDK Community:** `comm-016`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BM4J-r0-ebc7c794f288b2dd-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x080366e4)
- **Button Sequence:** `UP, DOWN, LEFT, RIGHT, A, B, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000018` · **ROM Table Address:** `0x080366e4`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BM4J
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `138` · RLE (`0x30`): `0` · Compressed Pointer Tables: `16` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`15` ASCII strings · `200` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `27` · LZ77 `0x11/12`: `38` · Huffman `0x13`: `19` · RLE `0x14/15`: `20`
- **Scene & Packaging Footprint:** `47` ROM pointer tables (`≥32` entries, `2` `≥200`) · `1` relative `u32` TOCs · `347` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003b88`, `0x003bc0`, `0x003d20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000814`, `0x003fb4`, `0x02cb04`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x02fbce`, `0x0929c2`, `0x0fbf5a`, `0x1132da`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
