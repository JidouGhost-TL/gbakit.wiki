# From TV Animation One Piece - Mezase! King of Berry

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AUSJ-r0-a26fb2c5622fb567.html)**

- **Full Release Title:** From TV Animation One Piece - Mezase! King of Berry (Japan)
- **Game Code / Family:** `AUSJ` / `AUS`
- **Release Key:** `AUSJ-r0-a26fb2c5622fb567`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `Flash 512K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Konami-Style Button-Combo Unlock (ROM table 0x080564a8)
- **Button Sequence:** `UP, UP, DOWN, DOWN, LEFT, RIGHT, LEFT, RIGHT, DOWN, LEFT, RIGHT, LEFT, RIGHT, LEFT, RIGHT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02021974` · **ROM Table Address:** `0x080564a8`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify AUSJ
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`2` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `32` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `12` · RLE `0x14/15`: `24`
- **Scene & Packaging Footprint:** `29` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0029d8`, `0x002a58`, `0x002a84` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x002df4`, `0x5fba4c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x4c1dc0`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aea10`, `0x0b07ac`, `0x0ca098`, `0x0d600e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
