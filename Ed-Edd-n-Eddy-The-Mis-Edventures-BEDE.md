# Ed, Edd n Eddy - The Mis-Edventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BEDE-r0-3885f9ba95fb1e8a.html)**

- **Full Release Title:** Ed, Edd n Eddy - The Mis-Edventures (USA) (En,Fr)
- **Game Code / Family:** `BEDE` / `BED`
- **Release Key:** `BEDE-r0-3885f9ba95fb1e8a`
- **Engine / SDK Community:** `comm-015`
- **Battery Save Media:** `None / unknown`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x0818af58)
- **Button Sequence:** `A, B, A, B, UP, DOWN, UP`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x020034C4` · **ROM Table Address:** `0x0818af58`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BEDE
```

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`87` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `13` ROM pointer tables (`≥32` entries, `0` `≥200`) · `104` relative `u32` TOCs · `167` OAM metasprite hits · FourCC archives: `GAX2`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x020058`, `0x020188`, `0x024540` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02465c`, `0x0246c0`, `0x02472c`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x01f644`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x779bf0`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x01f60c`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x779bf8`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x779bfc`
- **GameCube Joybus:** Register `REG_JOYSTAT` (`0x04000158`) literal at offset `0x779bec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x038516`, `0x72ec8a`, `0x75161c`, `0x752252`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
