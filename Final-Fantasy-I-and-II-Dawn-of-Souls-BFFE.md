# Final Fantasy I & II - Dawn of Souls

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFFE-r0-bbafb77d2be577ca.html)** · **[Save Format Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**

- **Full Release Title:** Final Fantasy I & II - Dawn of Souls (USA)
- **Game Code / Family:** `BFFE` / `BFF`
- **Release Key:** `BFFE-r0-bbafb77d2be577ca`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0825a2c4)
- **Button Sequence:** `A, SELECT, RIGHT, UP, B, SELECT, START, LEFT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03001F60` · **ROM Table Address:** `0x0825a2c4`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BFFE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy I & II - Dawn of Souls Save Map](Final-Fantasy-I-and-II-Dawn-of-Souls-BFFE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-i-and-ii-dawn-of-souls-bffe/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`118` ASCII strings · `33` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `74` ROM pointer tables (`≥32` entries, `14` `≥200`) · `315` relative `u32` TOCs · `414` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x72b4a4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x34ba9a`, `0x43b996`, `0x43cade`, `0x495712`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
