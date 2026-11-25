# Megaman - Battle Network 4 - Red Sun

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4WE-r0-69c5670b526993e5.html)** · **[Save Format Map](Megaman-Battle-Network-4-Red-Sun-Save-map)**

- **Full Release Title:** Megaman - Battle Network 4 - Red Sun (USA)
- **Game Code / Family:** `B4WE` / `B4W`
- **Release Key:** `B4WE-r0-69c5670b526993e5`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/B4WE-r0-69c5670b526993e5-boot.png)

## Verified Button-Combo Cheat

Zero-patch retail controller cheat (Wave 3), 4-way counterfactually verified in headless `libmgba` — see **[Button-Combo Cheats](Button-Combo-Cheats)**.

- **Effect:** Hidden Controller Sequence Unlock (ROM table 0x08048144)
- **Button Sequence:** `A, B, SELECT, START, LEFT, RIGHT, UP, DOWN, L, R`
- **Verdict:** Visual + RAM Unique Reaction (`CHEAT_UNIQUE_VISUAL_AND_RAM_REACTION`)
- **Target RAM Address:** `0x03002244` · **ROM Table Address:** `0x08048144`
- **Frame-Accurate Timing:** `boot=360f`, `hold=6f`, `release=6f`, `settle=60f`
- **Activation Indicator:** Headless libmgba 4-way counterfactual verified: unique 240x160 framebuffer and RAM/VRAM state transition distinct from control, wrong, and reversed inputs

```sh
gbakit cheat verify B4WE
```

| Before (Control) | After (Cheat Reaction) |
| :---: | :---: |
| ![Before (Control)](screenshots/cheats/B4WE_control.png) | ![After (Cheat Reaction)](screenshots/cheats/B4WE_reaction.png) |

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Megaman - Battle Network 4 - Red Sun Save Map](Megaman-Battle-Network-4-Red-Sun-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/megaman-battle-network-4-red-sun/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `5` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x26) (`8` ASCII strings · `2` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `15` · RLE `0x14/15`: `21`
- **Scene & Packaging Footprint:** `61` ROM pointer tables (`≥32` entries, `4` `≥200`) · `21` relative `u32` TOCs · `239` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`SRAM`)
- **Verified Deep Dive (Capcom):** `obfuscated_8digit_lotto_table`
- **Verified Format:** 8-char
- **Verified Alphabet:** `0123456789 (8-digit decimal)`
- **Verified ROM Offsets:** Pow10 Table: A3XE `0x0042cc` · BR5E `0x040d6c`
- **Storage Note:** 8-digit Lotto codes do not appear as plaintext ASCII, raw 0..9, single-byte XOR, or uncompressed u32/BCD tables in USA ROMs; Capcom packs/obfuscates Number Trader reward tables inside event/compressed structures.
