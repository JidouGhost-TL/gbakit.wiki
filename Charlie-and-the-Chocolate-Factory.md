# Charlie and the Chocolate Factory

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BCFE-r0-908aa26aa73dfd4e.html)** · **[Save Format Map](Charlie-and-the-Chocolate-Factory-Save-map)**

- **Full Release Title:** Charlie and the Chocolate Factory (USA) (En,Fr,Es,Nl)
- **Game Code / Family:** `BCFE` / `BCF`
- **Release Key:** `BCFE-r0-908aa26aa73dfd4e`
- **Engine / SDK Community:** `comm-029`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BCFE-r0-908aa26aa73dfd4e-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x0875e654)
- **Button Sequence:** `LEFT, RIGHT, L, R, START, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x02000009` · **ROM Table Address:** `0x0875e654`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify BCFE
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Charlie and the Chocolate Factory Save Map](Charlie-and-the-Chocolate-Factory-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/charlie-and-the-chocolate-factory/charlie-and-the-chocolate-factory.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/charlie-and-the-chocolate-factory/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `10` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `4587` · RLE (`0x30`): `175` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,848` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `16` · Huffman `0x13`: `2` · RLE `0x14/15`: `17`
- **Scene & Packaging Footprint:** `59` ROM pointer tables (`≥32` entries, `12` `≥200`) · `111` relative `u32` TOCs · `205` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07a1ea`, `0x0b7746`, `0x0b891e`, `0x27d0c6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
