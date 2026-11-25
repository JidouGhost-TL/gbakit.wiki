# Tennis no Ouji-sama 2004 - Stylish Silver

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4SJ-r0-dc8b8d42d2822073.html)** · **[Save Format Map](Tennis-no-Ouji-sama-2004-Stylish-Silver-Save-map)**

- **Full Release Title:** Tennis no Ouji-sama 2004 - Stylish Silver (Japan)
- **Game Code / Family:** `B4SJ` / `B4S`
- **Release Key:** `B4SJ-r0-dc8b8d42d2822073`
- **Engine / SDK Community:** `comm-014`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B4SJ-r0-dc8b8d42d2822073-boot.png) ![Loaded](screenshots/B4SJ-r0-dc8b8d42d2822073-loaded.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x082ffc14)
- **Button Sequence:** `UP, UP, DOWN, DOWN, L, R, L, R, B, SELECT`
- **Verdict:** RAM Unique Reaction (`CHEAT_UNIQUE_RAM_REACTION`)
- **Target RAM Address:** `0x030004A7` · **ROM Table Address:** `0x082ffc14`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique IWRAM/EWRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4SJ
```

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tennis no Ouji-sama 2004 - Stylish Silver Save Map](Tennis-no-Ouji-sama-2004-Stylish-Silver-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tennis-no-ouji-sama-2004-stylish-silver/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `48` · RLE (`0x30`): `1` · Compressed Pointer Tables: `5` · SDK Save Tags: `SRAM_F_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`40` ASCII strings · `169` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `64` ROM pointer tables (`≥32` entries, `7` `≥200`) · `21` relative `u32` TOCs · `326` OAM metasprite hits · FourCC archives: `KCEJ`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Password Classification:** Candidate Static Password Table (`candidate_static_table_no_ui`)
- **Static Password Table(s):** `0x504050` · `0x6ee080`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000668`, `0x0006e8`, `0x000714` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000bc0`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x0253f8`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0xf9b1ec`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11e4fa`, `0x119933a`, `0x11cfefe`, `0x136f8f6`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
