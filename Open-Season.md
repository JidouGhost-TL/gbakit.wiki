# Open Season

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BOAE-r0-f534d904a99b61e9.html)** · **[Save Format Map](Open-Season-Save-map)**

- **Full Release Title:** Open Season (USA) (En,Fr,Es)
- **Game Code / Family:** `BOAE` / `BOA`
- **Release Key:** `BOAE-r0-f534d904a99b61e9`
- **Engine / SDK Community:** `comm-019`
- **Battery Save Media:** `EEPROM 4K`

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0806e9e8)
- **Button Sequence:** `A, B, L, R, UP, DOWN, LEFT, RIGHT, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x03000078` · **ROM Table Address:** `0x0806e9e8`
- **Frame-Accurate Timing:** `boot=540f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BOAE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Open Season Save Map](Open-Season-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/open-season/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `39` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`422` ASCII strings · `5` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `18` · LZ77 `0x11/12`: `45` · Huffman `0x13`: `19` · RLE `0x14/15`: `31`
- **Scene & Packaging Footprint:** `27` ROM pointer tables (`≥32` entries, `3` `≥200`) · `58` relative `u32` TOCs · `290` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a7738`, `0x0a84d0`, `0x116644`, `0x130856`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
