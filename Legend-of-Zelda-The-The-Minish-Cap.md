# Legend of Zelda, The - The Minish Cap

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZME-r0-bedc74df62755f70.html)** · **[Save Format Map](Legend-of-Zelda-The-The-Minish-Cap-Save-map)**

- **Full Release Title:** Legend of Zelda, The - The Minish Cap (USA)
- **Game Code / Family:** `BZME` / `BZM`
- **Release Key:** `BZME-r0-bedc74df62755f70`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `EEPROM 64K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Multi-Cheat Table Sequence Unlock (ROM table 0x080e44ee)
- **Button Sequence:** `RIGHT, UP, DOWN, START, DOWN, DOWN`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000003` · **ROM Table Address:** `0x080e44ee`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BZME
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Legend of Zelda, The - The Minish Cap Save Map](Legend-of-Zelda-The-The-Minish-Cap-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/legend-of-zelda-the-the-minish-cap/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1394` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`7,123` ASCII strings · `21` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `39` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `101` ROM pointer tables (`≥32` entries, `6` `≥200`) · `122` relative `u32` TOCs · `168` OAM metasprite hits

### Verified ROM Offsets & Notes (Flagship / Capcom / Nintendo · Action-Adventure)

- **Verified Text Encoding:** Plain ASCII with binary control codes (0x06 0x00=player name, 0x07 <c>=color, 0x0A=NL, 0x00=END)
- **Relative u32 String Table:** `0x9B1DEC`
- **Sample String Offset:** `0x9b2789`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x139c0c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x138a00`, `0x138a14`, `0x138fac`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x307128`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x307224`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a7bd0`, `0x34d656`, `0x45f3c8`, `0x484b4e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
